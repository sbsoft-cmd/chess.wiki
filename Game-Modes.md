# Режимы игры

## Обзор

Проект поддерживает **пять** игровых режимов и **три** способа собрать команду 2×2. Режим определяется **вариантом** (`variant`) и **режимом** (`mode`) в `Hello`.

| Режим | `mode` (в `Hello`) | Игроков | Доска | Особенности |
|---|---|---|---|---|
| **Duel** | `duel` | 2 | 10×10 | Фигуры 10×10, запас, реинкарнация пешек |
| **Duel Freestyle** | `duel_freestyle` | 2 | 10×10 | Случайная расстановка back rank |
| **Classic 8×8** | `classic_8x8` | 2 | 8×8 | Классические шахматы, рокировка Фишера |
| **Classic 8×8 Freestyle** | `classic_8x8_freestyle` | 2 | 8×8 | Случайная расстановка back rank (шахматы Фишера) |
| **Team 2×2** | `team_2v2_*` | 4 | 16×10 | Два игрока в команде, Royal'ы (Prince/Princess), коронация |

**Варианты** (`variant` в `Hello`): `"8x8"`, `"8x8-freestyle"`, `"10x10"`, `"10x10-freestyle"`, `"16x10"`.

**Соответствие** (из `SetupState::mode_str`):

| `variant` | `mode` | Когда |
|---|---|---|
| `8x8` | `classic_8x8` | «8×8» |
| `8x8-freestyle` | `classic_8x8_freestyle` | «8×8 free» |
| `10x10` | `duel` | «10×10» |
| `10x10-freestyle` | `duel_freestyle` | «10×10 free» |
| `16x10` | `team_2v2_random` / `team_2v2_pick` / `team_2v2_explicit` | «16×10» + союзник/соперники |

## Duel (10×10)

**Два игрока**, доска **10×10**. Расширенный набор фигур.

### Начальная позиция

Ряд 0 (белые) и ряд 9 (чёрные), по центру (col 0..9):

```
[Eagle, Rook, Knight, Bishop, Queen, King, Bishop, Knight, Rook, Eagle]
```

Пешки — ряд 1 (белые) и ряд 8 (чёрные), col 0..9.

**Новые фигуры** (по сравнению с классикой):

| Фигура | Обозначение | Ход |
|---|---|---|
| **Eagle** (Орёл) | `N2` | Прыжок `(±1, ±3)` или `(±3, ±1)` — как расширенный конь |
| **Cheetah** (Гепард) | `R2` | Прыжок через **одну** фигуру по прямой/диагонали (как «дальнобойный конь») |
| **Genie** (Джинн) | `J` | Прыжок через **одну** фигуру по **8** направлениям (прямые + диагонали) |

### Запас и drop

У каждого игрока **запас**: `Cheetah`, `Genie`. **Drop** — поставить фигуру из запаса на **свою половину** (row 0..4 для белых, row 5..9 для чёрных), **кроме** пешек (только на `pawn_start_row`, с проверкой «нет своей пешки на этом столбце»).

**Пешки** — в запасе **нет** изначально, но **появляются** через **реинкарнацию**.

### Реинкарнация пешек

Срубленная пешка **не** исчезает — **возвращается** через **3 хода** своего цвета.

- `register_pawn_capture` — при взятии пешки → в очередь `reincarnating`.
- `tick_reincarnation` — **после** хода цвета → уменьшить счётчики, готовые — в запас (если в запасе **нет** пешки).
- `promote_from_queue` — после drop пешки (освободилось место) → взять готовую из очереди.

**Смысл**: пешки **не** заканчиваются, но **не** мгновенно — **стратегический** ресурс.

### Рокировка

**10×10** — **рокировка-обмен** любых двух **своих** фигур, если **хотя бы одна** «атакует» другую по своим правилам. **Для любой пары путь должен быть свободен** — это **запрещает** рокировку «через третью фигуру».

- **Джинн** и **фигура рядом** — **разрешено**.
- **Джинн** и **фигура через пустую клетку** — **разрешено** (если Джинн «достаёт»).
- **Джинн** и **фигура через фигуру** — **запрещено** (путь не свободен).
- **Две линейные фигуры** через **фигуру** — **запрещено**.
- **Две линейные фигуры** через **пустое** — **разрешено** (если «атакуют»).

`can_castle` для `board.cols() >= 10`:

```rust
if board.cols() >= 10 {
    if !is_path_clear(board, a, c) {
        return false;   // третья фигура на пути
    }
    let a_attacks_c = is_square_attacked_by_piece(board, a, c);
    let c_attacks_a = is_square_attacked_by_piece(board, c, a);
    return a_attacks_c || c_attacks_a;
}
```

### Превращение

Пешка на последней горизонтали — **промоушен** в `Queen`, `Rook`, `Bishop`, `Knight`, `Eagle`, `Cheetah`, `Genie` (7 вариантов, оверлей в UI). **Без** `King` (он **не** может быть получен).

## Duel Freestyle (10×10 free)

**Два игрока**, доска **10×10**, **случайная** расстановка back rank.

`apply_random_position` — `random_back_rank` возвращает **перемешанный** массив 10 фигур с **ограничениями**:

- **Слоны** (Bishop) — на **разных** цветах клеток (разная чётность `col`).
- **Орлы** (Eagle) — на **разных** цветах клеток.

Пешки — **стандартно** (ряд 1 и 8, col 0..9). Остальное — **как** в `duel`.

## Classic 8×8

**Два игрока**, доска **8×8**, **классические** шахматы.

### Начальная позиция

Стандартная: `[Rook, Knight, Bishop, Queen, King, Bishop, Knight, Rook]`, пешки — ряд 1 и 6.

**Фигуры**: только `King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn`. **Без** Eagle/Cheetah/Genie/Prince/Princess. **Запас** — **пуст** (drop **недоступен**). **Реинкарнация** — **не** работает.

### Рокировка (Фишер)

**Только** Король + Ладья. **Король** → **g1** (короткая) или **c1** (длинная); **Ладья** → **f1** или **d1**. **Независимо** от **исходных** позиций (Фишер).

`can_castle` для `board.cols() == 8`:

- Король и Ладья на **back row** своего цвета.
- **Путь** между ними **свободен** (игнорируя **сами** Короля и Ладью).
- Король **не** под шахом, **не** проходит **через** атакованную клетку, **не** приходит на атакованную.

`apply_castle_classic` — **перемещает** Короля и Ладью на **целевые** клетки.

### Превращение

Пешка на **последней** горизонтали — **промоушен** в `Queen`, `Rook`, `Bishop`, `Knight` (4 варианта, **без** Eagle/Cheetah/Genie).

## Classic 8×8 Freestyle

**Два игрока**, доска **8×8**, **случайная** расстановка back rank (шахматы Фишера).

`apply_random_position_8x8` — `random_back_rank_8x8` с **ограничениями**:

- **Король** — **между** двумя **Ладьями**.
- **Слоны** — на **разных** цветах клеток.
- Остальные (Q, N, N) — на **оставшихся**.

Пешки — **стандартно**. Рокировка — **Фишер** (как в `classic_8x8`). Превращение — 4 варианта.

## Team 2×2 (16×10)

**Четыре игрока**: **две команды** по **два** игрока. **Белые** (First + Second) vs **Чёрные** (First + Second).

### Доска и начальная позиция

Доска **16×10**. **Каждая** команда занимает **свою** половину (8 столбцов):

- **Белые**:
  - **Seat::First** — col 0..7, ряд 0.
  - **Seat::Second** — col 8..15, ряд 0.
- **Чёрные**:
  - **Seat::First** — col 0..7, ряд 9.
  - **Seat::Second** — col 8..15, ряд 9.

**Пешки** — ряд 1 (белые) и ряд 8 (чёрные), **по столбцам** своей команды.

**Back rank**:

| Seat | Ряд 0 (белые) / ряд 9 (чёрные) |
|---|---|
| **First** | `[Rook, Knight, Bishop, Eagle, Cheetah, Genie, Princess, Queen]` |
| **Second** | `[King, Prince, Genie, Cheetah, Eagle, Bishop, Knight, Rook]` |

**Royal'ы**: `Prince` (P2) — у **Second**, `Princess` (P3) — у **First**. **Бессмертны** — при взятии уходят в **укрытие** (слот справа), возвращаются через **кулдаун**.

### Очерёдность ходов

**Команда** делает **два** хода за **окно** (`moves_made_this_turn`):

- **Seat::First** → `moves_made = 1`, `last_seat_moved = Some(First)`.
- **Seat::Second** → `moves_made = 2`, `last_seat_moved = Some(Second)` → `reset_turn_counters()`, `current_player = opposite`.

**Правила**:

- **Один и тот же** Seat **не** может ходить **дважды** в одном окне (`last_seat_moved == Some(seat)` → отказ).
- **Seat::Second** **ждёт**, пока **Seat::First** сходит в этом окне (`last_seat_moved != Some(First)` → ждать, если First **активен**).
- **Если** Seat::First **выбыл** / **пропускает** / **должен вернуть Royal** — **Seat::Second** может ходить **сразу**.
- **`max_moves = 1`**, если в команде **остался один** активный игрок.

### Royal'ы (Prince / Princess)

**Бессмертны**. При взятии:

- `prince_hits += 1` / `princess_hits += 1`.
- `prince_in_holding = true` / `princess_in_holding = true`.
- `prince_cd = prince_hits` / `princess_cd = princess_hits` — **кулдаун** (сколько **своих** ходов **ждать**).

**Возврат** (`ReturnRoyal`):

- **Только** если `cd == 0`.
- **Только** на **свободные** клетки **своей** back row (без атаки).
- **После** возврата — `in_holding = false`, **ход** **засчитывается**.

**Если** Royal в укрытии и `cd > 0` — игрок **пропускает** ход (`must_skip_turn`).

**Если** Royal в укрытии и `cd == 0` — игрок **должен** вернуть Royal **первым** ходом (`must_return_royal`).

### Коронация

**Royal** (Prince / Princess) на **последней** горизонтали **соперника** — **победа** команды.

- **Белые**: `to.row == 9`.
- **Чёрные**: `to.row == 0`.

`apply_move_internal` — **ранний** `return` с `winner = Some(color)`, `end_reason = Coronation`. `check_team2v2_end` — **дублирует** проверку **после** любого хода (на случай, если Royal оказался на последней горизонтали **рокировкой**-обменом).

### Рокировка (16×10)

**Как** в `duel` (10×10) — **обмен** любых двух **своих** фигур, если **хотя бы одна** «атакует» другую. **Путь** должен быть **свободен**.

**Особенность**: рокировка **может** привести к **коронации** (если Royal «обменивается» с фигурой на последней горизонтали). `check_team2v2_end` **поймает** это **после** хода.

### Ничья (двухфазная)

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

**Причина двухфазности**: **команда** — **единый** субъект. **Один** игрок **не** может **сдать** команду **без** согласия партнёра.

### Сдача (двухфазная)

**Аналогично** ничьей: `OfferResignRequest` → партнёр `OfferResignConfirm` → `state.resign(color)`. **Или** `OfferResignDecline` → ничего.

**Отключение** игрока — **автоматическая** сдача **команды** (`check_team_eliminated`), **без** согласия партнёра (его **нет** онлайн).

### Превращение пешки

**Как** в `duel` — `Queen`, `Rook`, `Bishop`, `Knight`, `Eagle`, `Cheetah`, `Genie` (7 вариантов).

**Royal'ы** — **не** превращаются (они **уже** Royal'ы). Пешка **не** может стать Prince/Princess.

## Способы собрать команду 2×2

| Способ | `mode` | Как |
|---|---|---|
| **Random** | `team_2v2_random` | 4 одиночки в очередь → две пары → пул → две пары из пула → игра |
| **Pick** | `team_2v2_pick` | Приглашение партнёра по имени → пара в пул → **кросс-сведение** с random |
| **Explicit** | `team_2v2_explicit` | 4 имени в `Hello` (партнёр + 2 соперника) → все 4 онлайн и согласованы → игра |

### Random

1. Клиент шлёт `Hello { mode: "team_2v2_random" }`.
2. `lobby_task` → очередь `(variant, time_control, mode)`.
3. Когда **4** одиночки → **две** пары (`Seat::First` + `Seat::Second`).
4. Пары → **пул** `pair_pool`.
5. Когда **две** пары в пуле → **игра**.
6. `TeamFormed { partner_name, you_are }` **каждому**.

### Pick

1. Клиент шлёт `Hello { mode: "team_2v2_pick", partner_name: "..." }`.
2. `lobby_task` → **приглашение** (`InvitePartner`) → `InviteSent` / `InviteReceived`.
3. Партнёр **принимает** (`AcceptInvite`) → **пара** → пул.
4. **Кросс-сведение** (`try_start_cross`) с `team_2v2_random`:
   - В `pick`-пуле **одна** пара.
   - В `random`-очереди **≥2** одиночки.
   - → **игра**: pick-пара (белые) vs random-пара (чёрные).
5. `TeamFormed` **каждому**.

**Встречное приглашение** — **автоматически** создаёт пару (`handle_invite` → `crossed`).

### Explicit

1. Клиент шлёт `Hello { mode: "team_2v2_explicit", partner_name: "X", opponent_name: "Y,Z" }`.
2. `lobby_task` → `try_match_explicit`:
   - **Партнёр** `X` **онлайн** и **хочет** меня в партнёры.
   - **Соперники** `Y`, `Z` **онлайн** и **хотят** нас в соперники.
   - **Согласованы** `partner_opponents` у **обоих**.
3. **Пара** с **меньшим** `min(client_id)` — **белые**.
4. Игра.

**Требования**: все **4** имени в `Hello`, **все** **онлайн**, **все** **согласованы**. Иначе — **ждут**.

## Сравнение режимов

| Свойство | Duel | Classic 8×8 | Team 2×2 |
|---|---|---|---|
| Доска | 10×10 | 8×8 | 16×10 |
| Игроков | 2 | 2 | 4 |
| Фигуры | 10×10 набор | Классика | 10×10 + Royal'ы |
| Запас (drop) | ✅ Cheetah, Genie | ❌ | ❌ |
| Реинкарнация пешек | ✅ | ❌ | ❌ |
| Royal'ы | ❌ (только King) | ❌ (только King) | ✅ Prince / Princess |
| Коронация | ❌ | ❌ | ✅ |
| Рокировка | Обмен (путь свободен) | Фишер (K + R) | Обмен (путь свободен) |
| Ничья | Однофазная | Однофазная | Двухфазная |
| Сдача | Однофазная | Однофазная | Двухфазная |
| Freestyle | ✅ `duel_freestyle` | ✅ `classic_8x8_freestyle` | ❌ |

## Файлы

| Файл | Что |
|---|---|
| `chess_logic/src/state.rs` | `GameState::new` (Duel), `new_team_2v2_with_clock`, `new_classic_8x8_with_clock`, `new_classic_8x8_freestyle_with_clock`, `GameMode`, `apply_action`, `finish_turn`, `check_team2v2_end` |
| `chess_logic/src/board.rs` | `initial` (10×10), `initial_team_2v2` (16×10), `initial_classic_8x8` (8×8) |
| `chess_logic/src/piece.rs` | `PieceType` (K/Q/R/B/N/P/N2/R2/J/P2/P3), `Color`, `Seat`, `pawn_promotion_row`, `back_row` |
| `chess_logic/src/moves.rs` | `get_moves` (по типу фигуры), `eagle_moves`, `cheetah_moves`, `genie_moves` |
| `chess_logic/src/castle.rs` | `can_castle` (8×8 Фишер / 10×10+ обмен), `apply_castle`, `compute_castle_moves` |
| `chess_logic/src/reincarnation.rs` | `register_pawn_capture`, `tick_reincarnation`, `promote_from_queue` |
| `chess_logic/src/team.rs` | `PlayerState`, `TeamState`, `must_return_royal`, `must_skip_turn`, `is_active` |
| `chess_logic/src/freestyle.rs` | `random_back_rank` (10×10), `random_back_rank_8x8`, `apply_random_position`, `apply_random_position_8x8` |
| `chess_server/src/lobby.rs` | `try_match_random`, `try_match_explicit`, `handle_invite`, `handle_accept`, `try_start_cross`, `try_start_pairs` |
| `chess_server/src/session.rs` | `run_duel`, `run_team_2v2`, `DrawPhase`, `slot_index`, `partner_index`, `opponent_indices` |

## См. также

- [Сетевая подсистема](Network-Protocol) — TCP, JSON, `MAX_FRAME`, `History` отдельно
- [Графический стек](Graphical-Stack) — `winit` + `tiny-skia` + `softbuffer`
- [Архитектура](Architecture) — разделение ответственности сервер/клиент
- [Сборка и запуск](Build-and-Run) — `cargo run`, tmux-скрипты
- [Troubleshooting](Troubleshooting) — `sed -u`, `MAX_FRAME`, `NameTaken`, ...