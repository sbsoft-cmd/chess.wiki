# Графический стек

## Обзор

Проект использует **полностью CPU-рендеринг** — **без** GPU, **без** `wgpu`/`vulkan`/`opengl`, **без** системных GUI-тулкитов (Qt/GTK). Всё на **чистом Rust**, собирается под Linux/Windows/macOS **без** дополнительных зависимостей, кроме X11/Wayland на Linux (через `winit`).

| Компонент | Версия | Роль |
|---|---|---|
| **winit** | 0.30 | Окно, event loop, ввод (мышь, клавиатура), курсор, resize |
| **softbuffer** | 0.4 | Доступ к пиксельному буферу окна (CPU-рендеринг) |
| **tiny-skia** | 0.11 | 2D-растеризация: прямоугольники, круги, линии, пути, заливка, обводка, композиция пиксмапов |
| **fontdue** | 0.9 | Растеризация TTF-глифов в bitmap (для текста) |
| **image** | 0.25 | Декодирование PNG (фигуры), масштабирование, наложение обводки |

**Почему CPU, а не GPU**: шахматы 16×10 — это **2D** с **простыми** примитивами (прямоугольники, круги, спрайты). GPU-пайплайн (`wgpu`/`vulkan`: шейдеры, буферы, синхронизация) **сложнее** и **избыточен**. `tiny-skia` + `softbuffer` **быстрее** в разработке и **проще** в отладке.

**Почему не `egui`/`iced`/`slint`**: готовые GUI-фреймворки **скрывают** детали отрисовки доски, **сложнее** кастомизировать, **больше** зависимостей. `winit` даёт **полный контроль** над кадром.

**Почему не `sdl2`/`glutin`**: `winit` + `softbuffer` покрывают окно и буфер. `sdl2` — **лишняя** зависимость, `glutin` — **только** OpenGL (не нужен).

## Как устроен кадр

```
winit event loop
  └─ WindowEvent::RedrawRequested
       └─ App::render()
            ├─ render_setup()  или  render_game()
            │    ├─ tiny_skia::Pixmap  (CPU-буфер, RGBA, premultiplied)
            │    │    ├─ fill_rect / outline_rect / draw_path / draw_pixmap
            │    │    ├─ TextRenderer::draw_text  (fontdue → bitmap → blend)
            │    │    └─ draw_pixmap  (фигуры из атласа)
            │    └─ копирование Pixmap → surface buffer
            └─ softbuffer::Buffer::present()
```

1. **`Pixmap`** (`tiny-skia`) — CPU-буфер `width × height × 4` байта (RGBA, premultiplied).
2. Рисуем **всё** в `Pixmap`: фон, клетки, фигуры, подсветки, текст, оверлеи.
3. Копируем `Pixmap` в **`softbuffer::Buffer`** (формат `0x00RRGGBB` — конвертация RGBA → RGB).
4. `buffer.present()` — **softbuffer** отдаёт буфер окну (X11/Wayland/Win32/Cocoa).

**Нет** `wgpu`/`vulkan`/`opengl` — **всё** на CPU. Для шахмат 16×10 с 22 фигурами и простыми примитивами — **быстрее** и **проще**, чем GPU-пайплайн.

## Кэширование

Три уровня кэша — **ключ** к отзывчивости:

### `bg_pixmap` — кэш фона

`chess_client_ui/src/app.rs`:

```rust
pub struct App {
    pub(crate) pixmap: Pixmap,       // текущий кадр
    pub(crate) bg_pixmap: Pixmap,    // кэш фона
    pub(crate) bg_key: Option<BgKey>, // хеш состояния фона
    // ...
}
```

`BgKey` — **хеш** всего, что влияет на фон:

```rust
pub(crate) struct BgKey {
    pub(crate) board_hash: u64,          // хеш доски (фигуры, позиции)
    pub(crate) selected: Option<(i8, i8)>, // выделенная клетка
    pub(crate) current_player: Color,
    pub(crate) is_over: bool,
    pub(crate) my_color: Option<Color>,
    pub(crate) board_flipped: bool,      // перевёрнута ли доска
    pub(crate) dragging: bool,
    pub(crate) drag_from: Option<(i8, i8)>,
    pub(crate) dragging_reserve: bool,
    pub(crate) drag_from_reserve: Option<(Color, PieceType)>,
    pub(crate) draw_offer_from: Option<Color>,
    pub(crate) hovered_button: Option<ButtonKind>,
    pub(crate) promotion_open: bool,
    pub(crate) disconnect_open: bool,
    pub(crate) waiting: bool,
    pub(crate) last_move_from: Option<(i8, i8)>,
    pub(crate) last_move_to: Option<(i8, i8)>,
}
```

В `render_game`:

```rust
if self.bg_key.as_ref() != Some(&key) {
    self.redraw_bg(&key);   // перерисовать фон
}

{
    let bg_data = self.bg_pixmap.data();
    let dst = self.pixmap.data_mut();
    dst.copy_from_slice(bg_data);   // копировать фон в текущий кадр
}

// поверх — только динамика: часы, drag-фигура, оверлеи, тултип
self.draw_clocks();
if self.dragging { /* ... */ }
if self.promotion_pending.is_some() { self.draw_promotion_overlay(); }
// ...
```

**Экономия**: `redraw_bg` — **десятки** миллисекунд (все клетки, фигуры, имена, кнопки). `copy_from_slice` — **микросекунды**. Фон перерисовывается **только** при изменении `BgKey`.

### `PieceAtlas` — атлас фигур

`chess_client_ui/src/assets.rs`:

```rust
pub struct PieceAtlas {
    pub cell: u32,
    pixmaps: Vec<(Color, PieceType, Pixmap)>,        // с обводкой (для слота запаса)
    pixmaps_plain: Vec<(Color, PieceType, Pixmap)>,  // без обводки (для доски, drag)
    pixmaps_mine: Vec<(Color, PieceType, Pixmap)>,   // «моя» фигура (жёлтый контур)
}
```

- **22** фигуры × **3** варианта = **66** `Pixmap`.
- PNG **встроены** через `include_bytes!` (`assets/pieces/*.png`).
- `image::load_from_memory` → `RgbaImage` → `Lanczos3` resize под `cell` → `Pixmap`.
- Пересоздаётся **только** при `resize` (когда `cell` меняется).

**Три варианта**:

- **`pixmaps`** — с **программной** обводкой (Eagle/Cheetah/Genie/Pawn: чёрная у белых, белая у чёрных; толщина 1–2 px). Для **слота запаса**.
- **`pixmaps_plain`** — **без** обводки (K/Q/R/B/N — контур **уже** в PNG). Для **доски**, **drag**, **промоушена**.
- **`pixmaps_mine`** — **жёлтый** контур 2 px. Для **«своих»** фигур (owner == my_seat в 2×2).

### `TextRenderer` — кэш глифов

`chess_client_ui/src/text.rs`:

```rust
pub struct TextRenderer {
    font: Font,                                        // fontdue
    cache: HashMap<(char, u32), Glyph>,                // (символ, размер) → bitmap
}

struct Glyph {
    width: usize,
    height: usize,
    ymin: i32,          // смещение нижнего края bitmap от базовой линии
    bitmap: Vec<u8>,    // alpha
}
```

- **Глиф** растеризуется **один раз**, дальше — **только** blending.
- **Базовая линия**: `metrics.ymin` — чтобы буквы разной высоты (б, у, д, 1, 2) **не прыгали**.
- **Premultiplied alpha**: `src + dst * (1 - src.a)`.
- **Цвет и альфа** комбинируются: `final_a = glyph_a * color_a / 255`.

Шрифт **встроен** через `include_bytes!("../assets/fonts/DejaVuSansMono.ttf")` — **не** зависит от системных шрифтов, **одинаков** на всех ОС.

## Примитивы отрисовки

`chess_client_ui/src/app_render_board.rs`:

```rust
pub(crate) fn fill_rect(pixmap: &mut Pixmap, r: SetupRect, color: (u8, u8, u8));
pub(crate) fn outline_rect(pixmap: &mut Pixmap, r: SetupRect, color: (u8, u8, u8), width: f32);
pub(crate) fn fill_rect_rgba(pixmap: &mut Pixmap, x: f32, y: f32, w: f32, h: f32,
                             r: u8, g: u8, b: u8, a: u8);
pub(crate) fn outline_rect_rgba(pixmap: &mut Pixmap, x: f32, y: f32, w: f32, h: f32,
                                color: (u8, u8, u8), width: f32);
fn draw_circle_filled(pixmap: &mut Pixmap, cx: f32, cy: f32, r: f32, color: (u8, u8, u8));
fn draw_circle_outline_rgba(pixmap: &mut Pixmap, cx: f32, cy: f32, r: f32,
                            color: (u8, u8, u8), width: f32);
fn outline_cell(pixmap: &mut Pixmap, x: f32, y: f32, size: f32,
                color: (u8, u8, u8), width: f32);
fn draw_cell_corners(pixmap: &mut Pixmap, x: f32, y: f32, cell: f32,
                     color: (u8, u8, u8), thickness: f32);
```

Все — обёртки над `tiny_skia`:

- `Paint` + `fill_rect` — **заливка**.
- `Paint` + `Stroke` + `stroke_path` — **обводка**.
- `PathBuilder` + `push_circle` + `fill_path` — **круг**.
- `PixmapPaint { opacity, blend_mode, quality }` + `draw_pixmap` — **спрайт** с **прозрачностью** и **масштабом** (через `Transform`).

## Фигуры

### PNG → атлас

`assets.rs`:

```rust
struct RawPng {
    color: Color,
    piece_type: PieceType,
    bytes: &'static [u8],
}

const RAW_PNGS: &[RawPng] = &[
    RawPng { color: Color::White, piece_type: PieceType::King, bytes: include_bytes!("../assets/pieces/wK.png") },
    // ... 22 фигуры × 2 цвета
];
```

### Программная обводка

`outline_params`:

```rust
fn outline_params(color: Color, piece_type: PieceType) -> Option<([u8; 3], u32)> {
    // Для чёрных фигур обводку не рисуем вообще.
    if color == Color::Black { return None; }

    let color_rgb: [u8; 3] = match color {
        Color::White => [0, 0, 0],   // чёрная обводка
        Color::Black => [255, 255, 255],
    };

    match piece_type {
        PieceType::Cheetah => Some((color_rgb, 2)),
        PieceType::Eagle   => Some((color_rgb, 1)),
        PieceType::Genie   => Some((color_rgb, 1)),
        PieceType::Pawn    => Some((color_rgb, 1)),
        _ => None,   // K/Q/R/B/N — контур уже в PNG
    }
}
```

`add_outline_to_rgba` — **padding** + **расширение** каждого непрозрачного пикселя на `thickness` во **все** стороны + **оригинал** поверх. **Готово**.

### «Своя» фигура — жёлтый контур

Для 2×2: `board.get_owner(sq) == Some(my_seat)` → `pick_atlas_mine` → `pixmaps_mine` (жёлтый контур 2 px).

### Royal'ы (Prince / Princess)

King × 0.7 / Queen × 0.7, без обводки. В 2×2 — **бессмертны**: при взятии уходят в **укрытие** (слот справа), возвращаются через **кулдаун**.

## Ввод

`winit::event::WindowEvent`:

| Событие | Что делает |
|---|---|
| `CursorMoved` | `pointer_pos`, hover кнопок, drag threshold, `update_cursor` |
| `MouseInput { Pressed, Left }` | `mouse_pressed`, `handle_setup_click` / `handle_press_playing` |
| `MouseInput { Released, Left }` | drag&drop (фигура, запас, Royal), клики |
| `KeyboardInput` | setup (имя, соперник, союзник), `Enter`, `Backspace` |
| `Resized` | `resize()`: `Layout`, `SetupLayout`, `PieceAtlas`, `Pixmap`, `Surface::resize` |
| `ScaleFactorChanged` | `resize()` |
| `RedrawRequested` | `render()` |
| `CloseRequested` | `event_loop.exit()` |

**Координаты**: `cell_origin(col, row)` — **экранные** пиксели; `pixel_to_cell(px, py)` — **клетка** (с учётом `board_flipped`).

**Drag&drop**:

- `MouseInput::Pressed` → `mouse_pressed`, `mouse_press_x/y`.
- `CursorMoved` → если `mouse_pressed` и сдвиг > `drag_threshold` (5 px) → `dragging = true`, `drag_from = selected`.
- `MouseInput::Released` → если `dragging` и `pixel_to_cell` попал в `legal_moves`/`legal_castles` → `send_move`.

## Event loop

`winit::event_loop::EventLoop::new()` → `run_app(&mut app)` → `ApplicationHandler`:

```rust
impl ApplicationHandler for App {
    fn resumed(&mut self, event_loop: &ActiveEventLoop) {
        // создание окна (Window::default_attributes().with_inner_size(1600×1000))
        // softbuffer::Context, Surface
    }

    fn window_event(&mut self, event_loop: &ActiveEventLoop, _id: WindowId, event: WindowEvent) {
        // обработка событий
    }

    fn about_to_wait(&mut self, event_loop: &ActiveEventLoop) {
        let got = self.poll_net_events();
        if got { self.window.request_redraw(); }

        // таймеры: ничья, сдача, transient-сообщения, invite_retry
        // бот: try_bot_move (debug)
        // анимации: update_animations, has_animations → request_redraw

        let interval = if has_animations { 16ms }
                       else if self.dragging { 8ms }
                       else if has_running_clock { 100ms }
                       else { 30ms };
        event_loop.set_control_flow(ControlFlow::WaitUntil(Instant::now() + interval));
    }
}
```

**`ControlFlow::WaitUntil`** — **не** busy-loop, **не** жрёт CPU, **просыпается** ровно через `interval`.

## Анимации

**Нет** анимационного движка — **анимация** это **функция от времени**, вызываемая **каждый кадр**.

### Принцип

1. **Данные**: `start: Instant`, `duration: Duration`, `kind`, `cell`.
2. **Каждый кадр**: `t = (now - start) / duration` → **0.0 .. 1.0**.
3. **`t`** → **параметры** (`scale`, `opacity`, `x`, `y`, `angle`) через **функцию** (`ease_in`, `ease_out`, `sin`, `lerp`, `smoothstep`).
4. **`draw_pixmap`** с **`Transform`** + **`PixmapPaint { opacity }`** → **кадр**.

### Пример: объект «вырастает»

```rust
pub struct SpawnAnimation {
    pub cell: (i32, i32),
    pub start: Instant,
    pub duration: Duration,   // 300 мс
    pub sprite: SpriteId,
}

// в draw_animations
let t = (elapsed / a.duration.as_secs_f32()).clamp(0.0, 1.0);
let t_eased = 1.0 - (1.0 - t).powi(3);   // ease-out
let scale = 0.2 + 0.8 * t_eased;         // 0.2 → 1.0
let opacity = t_eased;                   // 0.0 → 1.0

let mut transform = Transform::identity();
transform = transform.pre_translate(cx, cy);
transform = transform.pre_scale(scale, scale);
transform = transform.pre_translate(-w / 2.0, -h / 2.0);

let paint = PixmapPaint {
    opacity,
    blend_mode: tiny_skia::BlendMode::SourceOver,
    quality: tiny_skia::FilterQuality::Bilinear,
};
self.pixmap.draw_pixmap(0, 0, sprite.as_ref(), &paint, transform, None);
```

### Пример: пульсация (циклическая)

```rust
let t = (elapsed % period) / period;   // 0..1 циклически
let scale = 1.0 + 0.2 * (t * std::f32::consts::PI * 2.0).sin();   // 1.0 → 1.2 → 1.0
```

### Пример: перемещение A → B

```rust
let t = (elapsed / duration).clamp(0.0, 1.0);
let t_eased = t * t * (3.0 - 2.0 * t);   // smoothstep

let x = fx + (tx - fx) * t_eased;
let y = fy + (ty - fy) * t_eased;

let mut transform = Transform::identity();
transform = transform.pre_translate(x - w / 2.0, y - h / 2.0);
self.pixmap.draw_pixmap(0, 0, sprite.as_ref(), &paint, transform, None);
```

### Пример: вспышка

`tiny-skia` **не** перекрашивает pixmap. **Варианты**:

1. **Два спрайта** — обычный + «яркий» — `draw_pixmap` с `opacity` на втором.
2. **`fill_rect` с alpha** поверх клетки:

```rust
let alpha = (255.0 * (1.0 - t)) as u8;   // 255 → 0
fill_rect_rgba(&mut self.pixmap, x, y, cell, cell, 255, 255, 255, alpha);
```

### Где хранить

```rust
pub struct App {
    pub animations: Vec<Animation>,
}

pub enum Animation {
    Spawn(SpawnAnimation),
    Pulse(PulseAnimation),
    Move(MoveAnimation),
    Rotate(RotateAnimation),
    Flash(FlashAnimation),
}
```

`update_animations` → `retain` (удаляет завершённые). `draw_animations` → рисует оставшиеся. `about_to_wait` → **16 мс** → `request_redraw`.

### Что уже есть для анимации

| Что | Где | Готово |
|---|---|---|
| `Instant::now()` | везде | ✅ |
| `about_to_wait` | `app.rs` | ✅ |
| `ControlFlow::WaitUntil` | `app.rs` | ✅ |
| `request_redraw` | везде | ✅ |
| `draw_pixmap` с `Transform` | drag-фигура, `draw_reserve_bg`, `draw_promotion_overlay` | ✅ |
| `PixmapPaint { opacity }` | `draw_reserve_bg` (dim), `draw_promotion_overlay` | ✅ |
| `Transform::pre_scale/pre_translate/pre_rotate_rad` | `tiny-skia 0.11` | ✅ |
| `fill_rect_rgba` с alpha | подсветки, оверлеи | ✅ |

**Ничего** нового из зависимостей. **Только** структуры `Animation` + `update` + `draw` + **16 мс** в `about_to_wait`.

## Ограничения (честно)

1. **CPU-рендеринг.** 10 000 **анимированных** спрайтов **одновременно** — **не** 60 FPS. **Сотни** — **легко**. **Culling** (только видимые) + **волна** (задержка по клеткам) — **решает**.
2. **`tiny-skia`** **не** умеет **шейдеры** (GPU-эффекты: размытие, свечение, искажения). **Только** CPU-примитивы: `fill_rect`, `stroke_path`, `fill_path`, `draw_pixmap` с `Transform`/`opacity`. Для **простых** анимаций (масштаб, поворот, прозрачность, сдвиг) — **достаточно**. Для **сложных** (particles, glow, distortion) — **нужен** GPU, **не** в этом стеке.
3. **`PixmapPaint::opacity`** — **только** **вся** картинка. **Не** градиент, **не** маска. Для **градиента** — **два** `fill_rect` с **разной** alpha **поверх** (или `PathBuilder` с `LinearGradient` — **есть** в `tiny-skia`).
4. **Нет** **встроенного** **easing** — **пишете** сами (`t`, `t²`, `smoothstep`, `sin`). **5 строк**.
5. **Нет** **сериализации** анимаций — **не** нужна (анимации **локальны**, **сервер** шлёт **состояние**, клиент **анимирует** **переход**).

## Файлы

| Файл | Что |
|---|---|
| `chess_client_ui/src/app.rs` | `App`, `BgKey`, `pixmap`, `bg_pixmap`, `resize`, `current_clock`, `update_cursor` |
| `chess_client_ui/src/app_render_board.rs` | `render_setup`, `render_game`, `redraw_bg`, `draw_highlights_bg`, `draw_check_highlight_bg`, `draw_reserve_bg`, `draw_names_bg`, `draw_game_over_bg`, `draw_clocks`, примитивы (`fill_rect`, `outline_rect`, `draw_circle_filled`, ...) |
| `chess_client_ui/src/app_render_buttons.rs` | `draw_buttons_bg`, `draw_tooltip_if_needed`, `draw_button_label`, `color_label`, иконки (`draw_flip_icon`, `draw_flag_icon`, `draw_handshake_icon`) |
| `chess_client_ui/src/app_render_overlays.rs` | `draw_promotion_overlay`, `draw_draw_offer_overlay`, `draw_disconnect_overlay`, `draw_waiting_overlay`, `draw_game_over_button`, `draw_transient_message`, `draw_draw_request_banner`, `draw_draw_offer_2v2_overlay`, `draw_resign_request_banner` |
| `chess_client_ui/src/assets.rs` | `PieceAtlas`, `RawPng`, `outline_params`, `add_outline_to_rgba`, `decode_and_scale` |
| `chess_client_ui/src/text.rs` | `TextRenderer`, `Glyph`, `draw_text`, `text_width`, `blend_over` |
| `chess_client_ui/src/layout.rs` | `Layout`, `MARGIN`, `LEFT_PANEL`, `RIGHT_PANEL`, `TOP_MARGIN`, `BOTTOM_MARGIN`, `cell_origin`, `pixel_to_cell` |
| `chess_client_ui/src/setup.rs` | `SetupState`, `SetupLayout`, `Rect`, `TIME_OPTIONS`, `VARIANT_*`, `LobbyView`, `Role` |
| `chess_client_ui/src/main.rs` | `main`, `EventLoop::new`, `run_app` |

## См. также

- [Сетевая подсистема](Network-Protocol) — TCP, JSON, `MAX_FRAME`, `History` отдельно
- [Архитектура](Architecture) — разделение ответственности сервер/клиент
- [Режимы игры](Game-Modes) — duel, classic_8x8, team_2v2
- [Сборка и запуск](Build-and-Run) — `cargo run`, tmux-скрипты
- [Troubleshooting](Troubleshooting) — `sed -u`, `MAX_FRAME`, `NameTaken`, ...