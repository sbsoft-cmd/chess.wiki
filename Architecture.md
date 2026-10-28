# Архитектура

## Обзор

Проект — **клиент-серверное** приложение для сетевых шахмат. **Сервер** — **единственный** источник истины: правила, состояние партии, часы, матчмейкинг, ничьи/сдачи, история. **Клиент** — **тонкий** терминал: отправляет **намерения** (`ClientCommand`), получает **состояние** (`ClientEvent`), **рисует**. Клиент **не** применяет ходы локально.

```
┌──────────────────────────────────────────────────────────────┐
│                        Workspace                             │
│                                                              │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐      │
│  │ chess_logic  │   │chess_protocol│   │ chess_client │      │
│  │  (правила)   │◄──│  (сообщения) │   │    _net      │      │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘      │
│         │                  │                  │              │
│         │                  │                  │              │
│  ┌──────▼───────┐   ┌──────▼───────┐   ┌──────▼───────┐      │
│  │chess_server  │   │              │   │chess_client  │      │
│  │  (Tokio)     │   │              │   │  _ui / _cli  │      │
│  └──────────────┘   │              │   └──────────────┘      │
│                     │              │                         │
└─────────────────────┴──────────────┴─────────────────────────┘
```

**Crate'ы** (workspace `Cargo.toml`):

| Crate | Роль | Зависит от |
|---|---|---|
| **`chess_logic`** | Правила игры: доска, фигуры, ходы, атаки, рокировки, часы, реинкарнация, `GameState`, сериализация | `serde`, `serde_json`, `thiserror`, `rand` |
| **`chess_protocol`** | Сетевые сообщения: `ClientMessage`, `ServerMessage`, `Hello`, `Welcome` | `chess_logic`, `serde`, `serde_json` |
| **`chess_server`** | TCP-сервер: `TcpListener`, `lobby_task`, `handle_client`, `run_duel`, `run_team_2v2` | `chess_logic`, `chess_protocol`, `tokio`, `tokio-util`, `futures`, `bytes`, `serde`, `serde_json`, `anyhow`, `tracing` |
| **`chess_client_net`** | Сетевой клиент: `spawn_client`, reader/writer, `ClientCommand`, `ClientEvent` | `chess_logic`, `chess_protocol`, `tokio`, `tokio-util`, `futures`, `bytes`, `serde`, `serde_json`, `anyhow`, `tracing` |
| **`chess_client_ui`** | Графический клиент: `winit`, `tiny-skia`, `softbuffer`, `fontdue`, `image` | `chess_logic`, `chess_protocol`, `chess_client_net`, `tokio`, `winit`, `softbuffer`, `tiny-skia`, `fontdue`, `image`, `rand` (debug), `tracing`, `tracing-subscriber`, `tracing-appender` |
| **`chess_client_cli`** | Терминальный клиент: stdin/stdout, `spawn_client` | `chess_logic`, `chess_protocol`, `chess_client_net`, `tokio`, `anyhow`, `tracing` |

## Принцип: сервер — авторитет, клиент — представление

**Сервер** — **единственный** источник истины. **Клиент** — **тонкий** терминал. **Нет** рассинхрона «у меня король под шахом, а у тебя нет». Сервер **всегда** прав.

### Что **на сервере**

- **`chess_logic`** — правила игры. **Авторитетно** применяется **только** сервером (`state.apply_action`).
- **`lobby_task`** — матчмейкинг: очередь, пары, приглашения, кросс-сведение.
- **`handle_client`** — `Hello`, регистрация, reader/writer, `ClientGone`.
- **`run_duel` / `run_team_2v2`** — игровая сессия: `tokio::select!` на `tick` (часы), `rx` игроков. `broadcast_all` `State` **после** каждого успешного хода. `History` + `GameOver` в конце.
- **Двухфазная ничья** (`DrawPhase::AwaitingPartner` → `AwaitingOpponents`) и **сдача** (`AwaitingResignPartner`) — таймаут 10 с.
- **`check_team_eliminated`** — при `Disconnected`: `remove_all_of_player`, `alive = false`, проверка «вся команда выбыла» → `Resign` / `Draw`.

### Что **на клиенте**

- **Отрисовка** — `winit` + `tiny-skia` + `softbuffer`. Кэш `bg_pixmap` (доска, фигуры, имена, кнопки), `PieceAtlas` (22 фигуры × 3 варианта), `TextRenderer` (глифы `fontdue`).
- **Ввод** — мышь (drag&drop, клики), клавиатура (setup). `pixel_to_cell`, `cell_origin`, `board_flipped`.
- **Локальная интерактивность** — выделение клетки (`select_cell`), подсветка легальных ходов (`legal_moves`/`legal_castles`/`drop_moves` — **запрашиваются** из `state`, но **рисуются** локально), drag-фигура под курсором, промоушен-оверлей (выбор фигуры), `pending_move_draw` (виртуальный сдвиг `from → to` до прихода `State` — **только** для отрисовки, **не** меняет `state`).
- **Оверлеи** — ничья, сдача, отключение, ожидание соперника, game over, просмотр истории (`review_index`), тултип.
- **Часы** — `current_clock()` **интерполирует** локально (`clock_local` + `clock_synced_at` + `Instant::now()`), чтобы стрелка шла **плавно** между `State` (раз в ход). **Сервер** — авторитет, клиент — **сглаживает**.
- **История** — `review_index`, `update_review_last_move`, `compute_last_move` (сравнение досок) — **только** для просмотра, **не** меняет `state`.
- **Debug-бот** (`#[cfg(debug_assertions)]`) — `try_bot_move`: собирает `moves` из `state`, выбирает случайный, шлёт `ClientCommand`. **Только** в debug. **Не** влияет на сервер (тот **валидирует**).
- **Setup** — имя, соперник, союзник, вариант, время, роль (человек/бот). **Не** отправляется на сервер, кроме `Hello`.

### Что клиент **не** делает

- **Не** применяет ходы к `state` — **ждёт** `State` от сервера. `pending_move_draw` — **только** отрисовка, `state` **не** меняется.
- **Не** решает, легален ли ход — `legal_moves` **запрашиваются** из `state`, но **финальное** слово — сервер (`apply_action` → `res.ok`). Если сервер отклонил — `ServerError`, клиент **откатывает** визуально.
- **Не** считает часы авторитетно — только **интерполирует** между `State`.
- **Не** решает, кто выиграл — `GameOver { reason }` от сервера.
- **Не** хранит `History` до конца игры — получает **один раз** `History { snapshots }`.

## Граница: `chess_logic` — **общая**, но **авторитетно** применяется **только** сервером

`chess_logic` — **библиотека** правил, используется **и** сервером, **и** клиентом:

- **Сервер**: `state.apply_action(...)` — **применяет** и **валидирует**. **Авторитет.**
- **Клиент**: `state.legal_moves(...)`, `state.legal_castles(...)` — **запрашивает** для подсветки. `state.board.get(...)` — для отрисовки. `state.is_over()` — для UI. **Не** применяет ходы.

**Почему общая, а не только на сервере**:

- Клиенту нужны **легальные ходы** для подсветки — иначе **дублировать** правила в UI (плохо: рассинхрон).
- Клиенту нужен **`GameState`** для отрисовки — он приходит в `State`.
- `serde`-сериализация `GameState` — **одна** на обоих концах.

**Риск**: клиент **мог бы** применить ход локально (`state.apply_move`) — но **не делает**, потому что **сервер** — авторитет. `pending_move_draw` — **только** отрисовка, `state` не трогает.

## Кто **что** решает — таблица

| Вопрос | Сервер | Клиент |
|---|---|---|
| Легален ли ход? | **Да** (`apply_action`) | Запрашивает `legal_moves` для **подсветки**, финально — сервер |
| Кто выиграл? | **Да** (`GameOver { reason }`) | Получает, рисует |
| Сколько времени? | **Да** (`Clock`, `tick`) | **Интерполирует** между `State` для плавности |
| Матчмейкинг? | **Да** (`lobby_task`) | Получает `Welcome` / `TeamFormed` |
| Ничья/сдача? | **Да** (`agree_draw`/`resign`, двухфазная) | Шлёт **намерение**, получает `GameOver` / `DrawOffer` |
| Рокировка легальна? | **Да** (`can_castle` + `is_path_clear`) | `legal_castles` для подсветки |
| История? | **Да** (`save_history`, `History` в конце) | Просмотр (`review_index`), **не** меняет `state` |
| Отрисовка? | **Нет** | **Да** (`winit`/`tiny-skia`/`softbuffer`) |
| Ввод? | **Нет** | **Да** (`winit`) |
| Промоушен? | **Да** (`promotion: Option<PieceType>` в `MakeMove`) | Оверлей выбора, шлёт `promotion` |
| Отключение? | **Да** (`Disconnected`, `check_team_eliminated`) | Показывает оверлей |
| Бот (debug)? | **Валидирует** | **Собирает** `moves`, выбирает случайный |

## Потоки и задачи

### Сервер

`#[tokio::main]` — **multi-thread** рантайм (`new_multi_thread`). Пул воркеров = **число CPU-ядер**. **Все** задачи — на этом пуле. **Отдельный** OS-поток на клиента **не** создаётся — создаётся **задача** (`tokio::spawn`).

```
main (multi-thread Tokio runtime, N воркеров)
├── lobby_task               (1 задача, владеет матчмейкингом)
├── handle_client (клиент 1) (1 задача)
│   ├── reader               (1 задача)
│   └── writer               (1 задача)
├── handle_client (клиент 2)
│   ├── reader
│   └── writer
├── ...
├── run_duel (игра 1)        (1 задача, владеет GameState)
└── run_team_2v2 (игра 2)    (1 задача, владеет GameState)
```

- **Каждый клиент** — `tokio::spawn(handle_client(...))`. **Не** OS-поток. **Задача**.
- **Внутри** `handle_client` — **две** задачи (`reader`, `writer`). **Не** OS-потока. **Задачи**.
- **Каждая игра** — `tokio::spawn(run_duel / run_team_2v2)`. **Не** OS-поток. **Задача**.
- **Лобби** — `tokio::spawn(lobby_task(...))`. **Одна** задача на **весь** сервер.

**Задачи** раскладываются по **N воркерам** планировщиком Tokio. 1000 клиентов = 1000 задач `handle_client` + 2000 reader/writer + N игр — **все** на **N** OS-потоках. **Не** 1000 потоков.

### Клиент

`chess_client_net/src/run.rs` — `spawn_client(host, port, hello)`:

1. Создаёт **Tokio runtime** в **отдельном** OS-потоке (`std::thread::spawn`).
2. `TcpStream::connect` → `Framed<LengthDelimitedCodec>`.
3. Шлёт `Hello`, эмитит `ClientEvent::Connected`.
4. **Reader-задача**: читает `ServerMessage`, конвертирует в `ClientEvent`, шлёт в **std mpsc** (UI-поток).
5. **Writer-задача**: читает `ClientCommand` из **tokio mpsc** (UI-поток), конвертирует в `ClientMessage`, шлёт в сокет.

**UI-поток** (`winit`, `main`) — **отдельный**, **не** Tokio. `poll_net_events` в `about_to_wait` **неблокирующе** читает `ev_rx.try_recv()` — **не** блокирует `winit`. `cmd_tx.send(...)` — **неблокирующий** (`UnboundedSender`).

**Почему задачи, а не потоки**: 100 клиентов = 100 задач = ~100 КБ стека на задачу (растёт по мере надобности) + переключение в user-space. 100 OS-потоков = 100 × 8 МБ стека + syscall-переключения. Задачи **дешевле** на порядки.

## Состояние и владение

**Главное правило**: **состояние** живёт **в одной** задаче, **никто** другой его **не** трогает. **Общение** — **каналы** (`mpsc`), **не** `Mutex`.

| Состояние | Где | Кто владеет | Кто читает/меняет |
|---|---|---|---|
| `GameState` | `run_duel` / `run_team_2v2` | **Сессия** (эксклюзивно) | **Только** сессия. Клиенты получают **копию** в `State` |
| `clients`, `names`, `queues`, `pairs`, `pair_pool`, `invites` | `lobby_task` | **Лобби** (эксклюзивно) | **Только** лобби. Остальные шлют `LobbyMsg` |
| `App` (UI) | `main` | **UI-поток** (эксклюзивно) | **Только** UI. Сеть — через каналы |
| `ClientEvent` | `ev_rx` (std mpsc) | Reader → UI | UI `try_recv` |
| `ClientCommand` | `cmd_tx` (tokio mpsc) | UI → Writer | Writer `recv` |
| `SessionEvent` | `to_session_tx` / `to_session_rx` | Reader → Сессия | Сессия `recv` |
| `ServerMessage` | `from_session_tx` / `from_session_rx` | Сессия → Writer | Writer `recv` |

**Почему нет `Mutex<GameState>`**: `state` **только** в `run_duel`/`run_team_2v2`. **Нет** разделяемого состояния между задачами. **Нет** гонок, **нет** дедлоков.

**Почему нет `Arc<Mutex<...>>` для лобби**: `lobby_task` — **единственный** владелец. Остальные шлют `LobbyMsg`. **Актор** — **последовательная** обработка, **безопасно**, **просто**.

## Жизненный цикл клиента

```
TCP connect
  │
  ├─ handle_client spawn
  │   ├─ Hello (таймаут 5 с)
  │   ├─ LobbyMsg::Register → ждём RegisterReply::Ok(id) / NameTaken
  │   ├─ reader spawn (ClientMessage → lobby_tx / to_session_tx)
  │   └─ writer spawn (from_session_rx → socket)
  │
  ├─ матч (lobby_task) → run_duel / run_team_2v2 spawn
  │   ├─ State → клиенты
  │   ├─ MakeMove → apply_action → State
  │   ├─ Resign → GameOver
  │   └─ GameOver → History + GameOver
  │
  ├─ ClientGone (EOF / writer abort)
  │   ├─ remove_client (имя, пары, приглашения)
  │   └─ PartnerLeft / InviteCancelled / InviteDeclined
  │
  └─ session return (все rx закрыты / game over)
```

**`handle_client`** — `tokio::select!` на reader/writer:

- **writer** умер (`FrameTooLong`, EOF на запись) → ждём **reader** (он пошлёт `SessionEvent::Disconnected`).
- **reader** умер (EOF от клиента) → **абортим** writer (`writer.abort()`), **не** ждём. Иначе writer висит на `from_session_rx.recv()`, если `from_session_tx` жив в лобби — `handle_client` не возвращается, `ClientGone` не отправляется, имя **не** освобождается → **следующая** регистрация с тем же именем получает `NameTaken`.

## Матчмейкинг (кратко)

`lobby_task` — **актор**, **единственный** владелец матчмейкинга. Обрабатывает `LobbyMsg`:

- **`Register`** — уникальность имени, очередь по `(variant, time_control, mode)`.
- **`Invite` / `AcceptInvite` / `DeclineInvite` / `CancelInvite`** — приглашения (`team_2v2_pick`), таймаут 10 с.
- **`LeaveLobby`** — выйти из очереди.
- **`ClientGone`** — удалить, освободить имя, уведомить партнёра.

**Режимы**:

- **`duel` / `classic_8x8` / `classic_8x8_freestyle`** — 2 игрока, очередь, матч по `(variant, time_control, mode)`. Именованный соперник (`opponent_name`) — приоритет.
- **`team_2v2_random`** — 4 одиночки в очередь → две пары → пул → две пары из пула → игра.
- **`team_2v2_pick`** — приглашение партнёра, пара в пул, **кросс-сведение** с `team_2v2_random`.
- **`team_2v2_explicit`** — 4 имени в `Hello`, все 4 онлайн и согласованы.

**Кросс-сведение** (`try_start_cross`) — в **тикере** (каждые 500 мс), **не** блокирует события.

## Сборка workspace

`Cargo.toml` (workspace):

```toml
[workspace]
resolver = "2"
members = [
    "chess_logic",
    "chess_protocol",
    "chess_server",
    "chess_client_net",
    "chess_client_cli",
    "chess_client_ui",
]
```

**Сборка**:

```bash
cargo build --release                    # все crate'ы
cargo build --release -p chess_server    # только сервер
cargo build --release -p chess_client_ui # только UI
```

**Зависимости** — **общие** в `[workspace.dependencies]` (`tokio`, `serde`, `winit`, `tiny-skia`, ...). **Каждый crate** — **свои** в `Cargo.toml`.

**`Cargo.lock`** — **коммитится** (бинарный проект, воспроизводимость, `--locked` в CI).

## Что **не** сделано (и почему)

- **Нет** `Mutex`/`RwLock` — **не** нужно: состояние **в одной** задаче, общение — **каналы**.
- **Нет** `Arc<GameState>` — **не** нужно: `state` **только** в сессии, клиенты получают **копию** в `State`.
- **Нет** thread pool на клиента — Tokio **сам** раскладывает задачи по воркерам.
- **Нет** `blocking`-операций в async — `serde_json` **CPU-bound**, но **быстрый** (микросекунды); при желании — `spawn_blocking`, но **не нужно** для шахмат.
- **Нет** GPU — **CPU-рендеринг** (`tiny-skia` + `softbuffer`) **достаточен** для 2D-шахмат.
- **Нет** TLS — **локальная** сеть. Для **интернета** — `tokio-rustls` или reverse proxy (Caddy/nginx). **Не** реализовано.

## Файлы

| Файл | Что |
|---|---|
| `Cargo.toml` (workspace) | `members`, `[workspace.dependencies]`, `[profile.release]` |
| `chess_logic/src/lib.rs` | `pub use` правил, `Board`, `GameState`, `Clock`, ... |
| `chess_logic/src/state.rs` | `GameState`, `GameAction`, `MoveResult`, `MoveError`, `apply_action`, `finish_turn` |
| `chess_logic/src/board.rs` | `Board`, `initial`, `initial_team_2v2`, `initial_classic_8x8`, `iter_pieces` |
| `chess_logic/src/attack.rs` | `is_square_attacked`, `filter_legal_moves`, `is_checkmate`, ... |
| `chess_logic/src/castle.rs` | `can_castle`, `apply_castle`, `compute_castle_moves` |
| `chess_logic/src/json.rs` | Сериализация `GameState` (**без** `history`), `Board`, `Clock` |
| `chess_protocol/src/lib.rs` | `ClientMessage`, `ServerMessage`, `Hello`, `Welcome` |
| `chess_server/src/main.rs` | `TcpListener`, `lobby_task` |
| `chess_server/src/client.rs` | `handle_client`, reader/writer, `ClientGone` |
| `chess_server/src/lobby.rs` | Матчмейкинг, приглашения, пары, кросс-сведение |
| `chess_server/src/session.rs` | `run_duel`, `run_team_2v2`, `DrawPhase`, `broadcast_all` |
| `chess_client_net/src/run.rs` | `spawn_client`, reader/writer, `MAX_FRAME` |
| `chess_client_net/src/commands.rs` | `ClientCommand` (UI → сеть) |
| `chess_client_net/src/events.rs` | `ClientEvent` (сеть → UI) |
| `chess_client_ui/src/app.rs` | `App`, `BgKey`, `NetHandle`, `poll_net_events` |
| `chess_client_ui/src/app_handlers.rs` | `start_game`, `send_move`, `poll_net_events`, `try_bot_move`, `return_to_setup` |
| `chess_client_ui/src/app_render_board.rs` | `render_game`, `redraw_bg`, ... |
| `chess_client_ui/src/main.rs` | `main`, `EventLoop::new`, `run_app` |
| `chess_client_cli/src/main.rs` | CLI: stdin/stdout, `spawn_client` |

## См. также

- [Сетевая подсистема](Network-Protocol) — TCP, JSON, `MAX_FRAME`, `History` отдельно
- [Графический стек](Graphical-Stack) — `winit` + `tiny-skia` + `softbuffer`
- [Режимы игры](Game-Modes) — duel, classic_8x8, team_2v2
- [Сборка и запуск](Build-and-Run) — `cargo run`, tmux-скрипты
- [Troubleshooting](Troubleshooting) — `sed -u`, `MAX_FRAME`, `NameTaken`, ...