# Сетевая подсистема

## Обзор

Проект использует **клиент-серверную архитектуру** поверх **TCP**. Сервер — **единственный** источник истины (правила, состояние партии, часы, матчмейкинг). Клиент отправляет **намерения** и получает **состояние**, которое **рисует**. Клиент **не** применяет ходы локально.

```
┌─────────────┐         TCP + JSON          ┌─────────────┐
│   Клиент    │ ◄─────────────────────────► │   Сервер    │
│ (UI / CLI)  │   length-delimited frames   │  (Tokio)    │
└─────────────┘                             └─────────────┘
```

**Транспорт**: TCP, поверх — **length-delimited фрейминг** (`tokio_util::codec::LengthDelimitedCodec`). Каждое сообщение — **JSON** с 4-байтовым префиксом длины (big-endian). **Максимальный кадр** — 64 МиБ (`MAX_FRAME = 1 << 26`), **одинаково** на сервере и клиенте.

**Почему TCP, а не UDP**: шахматы требуют **гарантированной доставки** и **порядка** (ходы, `State`, `History`). TCP даёт это «из коробки».

**Почему length-delimited, а не голый TCP**: нужно **отличать границы** JSON-сообщений. `LengthDelimitedCodec` даёт чёткие границы, не требуя парсить поток вручную.

**Почему JSON, а не бинарный протокол**: **отлаживаемость** (читается глазами), **расширяемость** (`serde(tag = "type")` — новые варианты без ломания старых клиентов). Для шахмат **объём** не критичен (`State` ~100 КБ, `History` ~4 МиБ).

## Протокол сообщений

`chess_protocol/src/lib.rs` — два enum'а с `serde(tag = "type", content = "payload")`:

```rust
#[derive(Serialize, Deserialize)]
#[serde(tag = "type", content = "payload", rename_all = "snake_case")]
pub enum ClientMessage {
    Hello(Hello),
    MakeMove { from: Square, to: Square, promotion: Option<PieceType> },
    Castle { a: Square, c: Square },
    Drop { piece: PieceType, to: Square },
    ReturnRoyal { royal_pt: PieceType, to: Square },
    OfferDraw, AcceptDraw, DeclineDraw, Resign, RequestState,
    OfferDrawRequest, OfferDrawConfirm, OfferDrawDecline,
    OfferResignRequest, OfferResignConfirm, OfferResignDecline,
    InvitePartner { target_name: String },
    CancelInvite, LeaveLobby,
    AcceptInvite { from_name: String },
    DeclineInvite { from_name: String },
}

#[derive(Serialize, Deserialize)]
#[serde(tag = "type", content = "payload", rename_all = "snake_case")]
pub enum ServerMessage {
    Welcome(Welcome),
    State(GameState),
    Error { message: String, code: Option<String> },
    GameOver { reason: EndReason },
    History { snapshots: Vec<HistorySnapshot> },
    DrawOffer { by: Color, by_names: Option<[String; 2]> },
    DrawDeclined,
    DrawOfferAccepted { by_color: Color, by_seat: Seat },
    OpponentDisconnect,
    ConnectionLost,
    PartnerLeft { partner_name: String },
    InviteSent { to_name: String },
    InviteReceived { from_name: String, variant: String, time_control: String },
    InviteCancelled { from_name: String },
    InviteDeclined { by_name: String },
    InviteError { code: String, message: String },
    TeamFormed { partner_name: String, you_are: Seat },
    DrawRequestToPartner { from_name: String },
    DrawRequestDeclined,
    ResignRequestToPartner { from_name: String },
    ResignRequestDeclined,
    TeamResigned { by_color: Color },
}
```

**JSON-тег `type`** — **имя варианта** в `snake_case` (`make_move`, `state`, `game_over`, ...). **`content`** — **payload**. **Пример**:

```json
{"type":"make_move","payload":{"from":{"col":4,"row":1},"to":{"col":4,"row":3},"promotion":null}}
{"type":"state","payload":{"mode":"duel","position":{"cols":10,"rows":10,"cells":[...]},"current_player":"w",...}}
```

## Жизненный цикл соединения

```
Клиент                              Сервер
  │                                   │
  ├── TCP connect ───────────────────►│
  ├── Hello {name, variant, mode, ───►│  (таймаут 5 с на Hello)
  │          time_control, ...}       │
  │                                   ├── LobbyMsg::Register → lobby_task
  │◄── Welcome {color, seat, ...} ────┤  (или ServerMessage::Error {code:"name_taken"})
  │◄── State (начальная позиция) ─────┤
  │                                   │
  ├── MakeMove / Castle / Drop ──────►├── apply_action → broadcast State всем
  │◄── State (после хода) ────────────┤
  │                                   │
  ├── Resign / OfferDraw ────────────►├── GameOver / DrawOffer
  │◄── GameOver {reason} ─────────────┤
  │◄── History {snapshots} ───────────┤  (один раз, в конце игры)
```

**`Hello`** — **первое** сообщение. **Таймаут** — **5 с** (`HELLO_TIMEOUT`). Содержит:

```rust
pub struct Hello {
    pub version: Option<String>,
    pub name: String,
    pub variant: String,           // "8x8", "10x10", "16x10", ...
    pub time_control: String,      // "300+3", "none", ...
    pub mode: String,              // "duel", "classic_8x8", "team_2v2_pick", ...
    pub opponent_name: Option<String>,
    pub partner_name: Option<String>,
}
```

**`Welcome`** — **ответ** на `Hello`. Содержит **цвет**, **seat** (для 2×2), **имя соперника/партнёра**, **список соперников** (2×2).

## Ключевое решение: `History` отдельным сообщением

**`History` не входит в `State`**. Это **осознанное** решение.

`HistorySnapshot` содержит **полную доску** (16×10 = 160 клеток, ~15 КБ JSON) + `white_team` + `black_team` + `reserve` + `reincarnating`. Если пихать историю в **каждый** `State`:

- `State` растёт **линейно** с числом ходов.
- Через N ходов `State` **превышает** `MAX_FRAME` (1 МиБ) → `sink.send` → `Err(FrameTooLong)` → **writer падает**.
- `State` **перестаёт доходить** до клиента.
- Боты **спамят** ходами, получают отказы, зацикливаются.

**Поэтому**:

- **`State`** — **компактный** (только **актуальное** положение, **без** истории). **Всегда** < 1 МиБ.
- **`History`** — **отдельное** сообщение **один раз** в **конце** игры. Может быть **большим** (4 МиБ для 278 снапшотов), но **`MAX_FRAME = 64 МиБ`** — **с запасом**.

## Серверная архитектура

`chess_server/src/main.rs`:

```rust
#[tokio::main]
async fn main() -> Result<()> {
    let (lobby_tx, lobby_rx) = mpsc::unbounded_channel::<LobbyMsg>();
    tokio::spawn(lobby_task(lobby_rx));
    let listener = TcpListener::bind("0.0.0.0:8080").await?;
    loop {
        tokio::select! {
            _ = tokio::signal::ctrl_c() => return Ok(()),
            res = listener.accept() => {
                let (socket, peer) = res?;
                let lobby_tx = lobby_tx.clone();
                tokio::spawn(client::handle_client(socket, peer, lobby_tx));
            }
        }
    }
}
```

**`lobby_task`** — **одна** задача, **единственный** владелец матчмейкинга (`clients`, `names`, `queues`, `pairs`, `pair_pool`, `invites`). **Все** клиенты шлют `LobbyMsg` в **один** канал. **Последовательная** обработка — **нет** гонок, **нет** `Mutex`.

**`handle_client`** — **своя** задача на клиента:

1. Читает `Hello` (таймаут 5 с).
2. Регистрируется в лобби через `LobbyMsg::Register`, ждёт `RegisterReply::Ok(id)` или `NameTaken`.
3. Запускает **reader** (читает `ClientMessage`, лобби-команды → `lobby_tx`, остальное → `to_session_tx`) и **writer** (читает `from_session_rx`, шлёт в сокет).
4. `tokio::select!` ждёт первого завершения:
   - **writer** умер (`FrameTooLong`, EOF на запись) → ждём **reader** (он пошлёт `SessionEvent::Disconnected`).
   - **reader** умер (EOF от клиента) → **абортим** writer (`writer.abort()`), **не** ждём. Иначе writer висит на `from_session_rx.recv()`, если `from_session_tx` жив в лобби — `handle_client` не возвращается, `ClientGone` не отправляется, имя **не** освобождается → **следующая** регистрация с тем же именем получает `NameTaken`.

**`run_duel` / `run_team_2v2`** — **своя** задача на игру. **Владеет** `GameState` **эксклюзивно**. `tokio::select!` на `tick` (1 с, часы), `rx` игроков. `broadcast_all` `State` **после** каждого успешного хода.

## Клиентская архитектура

`chess_client_net/src/run.rs` — `spawn_client(host, port, hello)`:

1. Создаёт **Tokio runtime** в **отдельном** OS-потоке (UI-поток не блокируется).
2. `TcpStream::connect` → `Framed<LengthDelimitedCodec>`.
3. Шлёт `Hello`, эмитит `ClientEvent::Connected`.
4. **Reader-задача**: читает `ServerMessage`, конвертирует в `ClientEvent`, шлёт в **std mpsc** (UI-поток).
5. **Writer-задача**: читает `ClientCommand` из **tokio mpsc** (UI-поток), конвертирует в `ClientMessage`, шлёт в сокет.

UI (`chess_client_ui`) **не знает** про Tokio — общается через **каналы**:

```rust
pub struct NetHandle {
    pub cmd_tx: tokio::sync::mpsc::UnboundedSender<ClientCommand>,  // UI → writer
    pub ev_rx: std::sync::mpsc::Receiver<ClientEvent>,              // reader → UI
    pub _join: std::thread::JoinHandle<()>,
}
```

`poll_net_events` в `about_to_wait` вычитывает **все** накопленные `ClientEvent` за один вызов (`try_recv` в цикле) — **не** блокирует `winit`.

CLI (`chess_client_cli`) использует **тот же** `spawn_client`, но читает `ClientEvent` в **отдельном** std-потоке и печатает в stdout.

## Матчмейкинг

`lobby_task` обрабатывает `LobbyMsg`:

| Команда | Что делает |
|---|---|
| `Register` | Регистрирует клиента (уникальность имени), ставит в очередь по `(variant, time_control, mode)` |
| `Invite` | Приглашение партнёра (`team_2v2_pick`), таймаут 10 с |
| `AcceptInvite` | Принять приглашение → пара |
| `DeclineInvite` | Отклонить |
| `CancelInvite` | Отменить своё приглашение |
| `LeaveLobby` | Выйти из очереди |
| `ClientGone` | Клиент отключился → удалить, освободить имя, уведомить партнёра |

**Режимы**:

- **`duel`** / **`classic_8x8`** / **`classic_8x8_freestyle`** — 2 игрока, очередь `classic_8x8`, матч по `(variant, time_control, mode)`. **Именованный** соперник (`opponent_name`) — приоритет.
- **`team_2v2_random`** — 4 одиночки в очередь, собираются в **две пары**, пары идут в **пул**, две пары из пула → **игра**.
- **`team_2v2_pick`** — приглашение партнёра по имени, пара идёт в пул, **кросс-сведение** с `team_2v2_random` (pick-пара + 2 random-одиночки).
- **`team_2v2_explicit`** — 4 имени в `Hello` (партнёр + 2 соперника), все 4 должны быть онлайн и согласованы.

**Кросс-сведение** (`try_start_cross`) — в **тикере** (каждые 500 мс), **не** блокирует события.

## Двухфазная ничья (2×2)

```
Игрок A (Seat::First) ── OfferDrawRequest ──► партнёр B (Seat::Second)
                                              │
                     ◄── DrawRequestToPartner ─┤ (B решает)
                                              │
B ── OfferDrawConfirm ──────────────────────► сервер
                                              │
                                              ├── DrawOffer ──► соперники C, D
                                              │                  │
C ── AcceptDraw ─────────────────────────────►│                  │
D ── AcceptDraw ─────────────────────────────►│                  │
                                              │                  │
                                              ├── agree_draw() ──┴── State (is_draw=true)
```

**Фазы**: `Idle` → `AwaitingPartner` (таймаут 10 с) → `AwaitingOpponents` (таймаут 10 с). **Обе** соперника **должны** согласиться (`accepted[0] && accepted[1]`).

**Сдача** (2×2) — **аналогично**: `OfferResignRequest` → партнёр `OfferResignConfirm` → `state.resign(color)`.

## Обработка отключений

**`SessionEvent::Disconnected`** от reader'а → `process_slot_event`:

1. `board.remove_all_of_player(color, seat)` — **удалить** все фигуры игрока.
2. `player.alive = false`, `prince_in_holding = false`, `princess_in_holding = false`.
3. `check_team_eliminated` — если **вся** команда выбыла → `Resign` (победа соперника) / `Draw` (обе выбыли).
4. `broadcast_all` — **всем** оставшимся.

**`ClientGone`** в лобби → `remove_client`: **освободить** имя, **распустить** пару (`PartnerLeft` партнёру), **отменить** приглашения (`InviteCancelled`/`InviteDeclined`).

## Устойчивость

| Механизм | Где | Что делает |
|---|---|---|
| `MAX_FRAME = 64 МиБ` | сервер + клиент | **Должен совпадать** — иначе «сервер отправил, клиент не принял» |
| `history` не в `State` | `json.rs` | `State` **компактный**, всегда < 1 МиБ |
| `writer.abort()` при EOF reader'а | `handle_client` | `handle_client` **всегда** возвращается → `ClientGone` **всегда** отправляется |
| Дождаться reader'а при смерти writer'а | `handle_client` | Сессия **корректно** завершается (`Disconnected` → `alive = false`) |
| `broadcast_all` логирует `Err` | `session.rs` | Видно **мёртвые** слоты |
| `pending_move_draw` в UI | `app_handlers.rs` | Виртуальный сдвиг `from → to` до прихода `State` — фигура **не** мигает при drag&drop |
| `waiting_for_state` (2 с) | `app.rs` | Если `State` не пришёл — разблокировать бота, **запросить** `RequestState` |
| `consecutive_server_errors` (3) | `app_handlers.rs` | После 3 `ServerError` подряд — **выключить** бота (защита от зацикливания) |

## Известные ограничения

1. **`MAX_FRAME = 64 МиБ`** — для **очень** длинных партий (1000+ ходов в 2×2) `History` может **не** влезть. **Правильное** решение — **компактная** история (`Vec<MoveRecord>` вместо `Vec<HistorySnapshot>`), в 300 раз меньше. Для текущих задач **не** нужно.
2. **Голый TCP** — для **локальной** сети. Для **интернета** — **TLS** (`tokio-rustls`) или **reverse proxy** (Caddy/nginx). **Не** реализовано.
3. **Нет** **реконнекта** — при `ConnectionLost` клиент **показывает** оверлей, **не** переподключается. **Полноценный** реконнект требует **токена** сессии (`game_id` + `seat`).
4. **Нет** **сжатия** — JSON **большой** (`State` ~100 КБ, `History` ~4 МиБ). Для **медленных** каналов — `flate2`/`zstd`.
5. **Нет** **keep-alive** — `TcpStream` **без** `set_keepalive`. Мёртвое соединение (спящий режим, VPN) висит **вечно**. Для **интернета** — **добавить** (`socket2`).

## Диаграмма последовательности (duel)

```mermaid
sequenceDiagram
    participant C as Клиент
    participant S as Сервер
    C->>S: TCP connect
    C->>S: Hello {name, variant, mode}
    S->>C: Welcome {color, game_id}
    S->>C: State (начальная)
    C->>S: MakeMove {from, to}
    S->>C: State (после хода)
    C->>S: MakeMove {from, to}
    S->>C: State (после хода)
    C->>S: Resign
    S->>C: State (is_over=true)
    S->>C: History {snapshots}
    S->>C: GameOver {reason=Resign}
```

## Диаграмма последовательности (2×2, ничья)

```mermaid
sequenceDiagram
    participant A as Игрок A (First)
    participant B as Партнёр B (Second)
    participant S as Сервер
    participant C as Соперник C
    participant D as Соперник D
    A->>S: OfferDrawRequest
    S->>B: DrawRequestToPartner {from_name: A}
    B->>S: OfferDrawConfirm
    S->>C: DrawOffer {by: White, by_names: [A, B]}
    S->>D: DrawOffer {by: White, by_names: [A, B]}
    C->>S: AcceptDraw
    S->>A: DrawOfferAccepted {by: C}
    S->>B: DrawOfferAccepted {by: C}
    S->>D: DrawOfferAccepted {by: C}
    D->>S: AcceptDraw
    S->>A: State (is_draw=true)
    S->>B: State (is_draw=true)
    S->>C: State (is_draw=true)
    S->>D: State (is_draw=true)
    S->>A: History
    S->>B: History
    S->>C: History
    S->>D: History
    S->>A: GameOver {reason=Draw}
    S->>B: GameOver {reason=Draw}
    S->>C: GameOver {reason=Draw}
    S->>D: GameOver {reason=Draw}
```

## Файлы

| Файл | Что |
|---|---|
| `chess_protocol/src/lib.rs` | `ClientMessage`, `ServerMessage`, `Hello`, `Welcome` |
| `chess_client_net/src/run.rs` | `spawn_client`, reader/writer, `MAX_FRAME` |
| `chess_client_net/src/commands.rs` | `ClientCommand` (UI → сеть) |
| `chess_client_net/src/events.rs` | `ClientEvent` (сеть → UI) |
| `chess_server/src/main.rs` | `TcpListener`, `lobby_task` |
| `chess_server/src/client.rs` | `handle_client`, reader/writer, `ClientGone` |
| `chess_server/src/lobby.rs` | Матчмейкинг, приглашения, пары, кросс-сведение |
| `chess_server/src/session.rs` | `run_duel`, `run_team_2v2`, `DrawPhase`, `broadcast_all` |
| `chess_logic/src/json.rs` | Сериализация `GameState` (**без** `history`), `Board`, `Clock` |

## См. также

- [Архитектура](Architecture) — разделение ответственности сервер/клиент
- [Графический стек](Graphical-Stack) — `winit` + `tiny-skia` + `softbuffer`
- [Режимы игры](Game-Modes) — duel, classic_8x8, team_2v2
- [Сборка и запуск](Build-and-Run) — `cargo run`, tmux-скрипты
- [Troubleshooting](Troubleshooting) — `sed -u`, `MAX_FRAME`, `NameTaken`, ...