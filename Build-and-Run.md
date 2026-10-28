# Сборка и запуск

## Требования

| Компонент | Минимум | Рекомендуется |
|---|---|---|
| **Rust** | 1.75 (`rust-version` в workspace) | stable (последняя) |
| **OS** | Linux / Windows / macOS | Linux (X11/Wayland) |
| **CPU** | Любой x86_64 / ARM64 | — |
| **GPU** | **Не нужен** (CPU-рендеринг) | — |
| **X11/Wayland** (Linux) | Обязательно для UI | — |

**Проверка Rust**:

```bash
rustc --version
cargo --version
```

Если Rust не установлен — [rustup.rs](https://rustup.rs/):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Сборка

### Все crate'ы

```bash
cargo build --release
```

— соберёт **все** бинарники: `chess_server`, `chess_client_ui`, `chess_client_cli` (и все библиотеки). Артефакты — в `target/release/`.

### Отдельный crate

```bash
cargo build --release -p chess_server
cargo build --release -p chess_client_ui
cargo build --release -p chess_client_cli
```

### Debug-сборка

```bash
cargo build
```

— **быстрее** компилируется, **медленнее** работает. В debug **включён** бот (`#[cfg(debug_assertions)]` в `chess_client_ui`).

**Debug vs Release**:

| | Debug | Release |
|---|---|---|
| Скорость компиляции | Быстро | Медленно (`lto = "fat"`, `codegen-units = 1`) |
| Скорость работы | Медленно | Быстро (`opt-level = 3`) |
| Размер бинарника | Большой | Маленький (`strip = "symbols"`) |
| Бот в UI | ✅ | ❌ (только `debug_assertions`) |
| Отладочные символы | ✅ | ❌ |

### Профиль release

`Cargo.toml` (workspace):

```toml
[profile.release]
lto = "fat"           # полная LTO — медленная сборка, быстрый код
codegen-units = 1     # один codegen unit — лучше оптимизация
opt-level = 3         # максимальная оптимизация
strip = "symbols"     # убрать символы — меньше бинарник
panic = "abort"       # без размотки стека — меньше бинарник, быстрее
```

**Минус `panic = "abort"`**: `catch_unwind` **не** работает, паника **убивает** процесс. Для **сервера** — **приемлемо** (supervisor/systemd перезапустит). Для **UI** — **приемлемо** (пользователь перезапустит).

## Запуск

### Сервер

```bash
cargo run --release -p chess_server
# или
./target/release/chess_server
```

— слушает `0.0.0.0:8080`. Логи — в **stderr** (`RUST_LOG=info` по умолчанию).

**Порт занят** — изменить в `chess_server/src/main.rs`:

```rust
let addr = "0.0.0.0:8080";
```

### Клиент UI

```bash
cargo run --release -p chess_client_ui
# или
./target/release/chess_client_ui
```

— открывает окно **1600×1000**, подключается к `127.0.0.1:8080`.

**Host/port** — **захардкожены** в `chess_client_ui/src/app_handlers.rs` (`start_game`):

```rust
let (cmd_tx, ev_rx, join) = chess_client_net::spawn_client("127.0.0.1".into(), 8080, hello);
```

Для **другого** хоста — **изменить** или **вынести** в `SetupState` (см. [Roadmap](Roadmap)).

### Клиент CLI

```bash
cargo run --release -p chess_client_cli -- <name> <host>
# или
./target/release/chess_client_cli <name> <host>
```

**Аргументы**:

- `<name>` — имя игрока (по умолчанию `"cli"`).
- `<host>` — хост сервера (по умолчанию `"127.0.0.1"`). Порт — **всегда** `8080`.

**Пример**:

```bash
./target/release/chess_client_cli Alice 192.168.1.100
```

### Порядок запуска

1. **Сервер** — **первым**. Слушает порт.
2. **Клиенты** — **после**. Подключаются к серверу.

Если клиент **запущен** **до** сервера — `ConnectionLost: сервер закрыл соединение` (TCP **не** установится). **Перезапустить** клиент **после** сервера.

## Логи

### Уровень логирования

`RUST_LOG` — **переменная** окружения (через `EnvFilter`):

```bash
RUST_LOG=info   ./target/release/chess_server
RUST_LOG=debug  ./target/release/chess_server
RUST_LOG=warn   ./target/release/chess_server
RUST_LOG=chess_server=debug,chess_logic=trace ./target/release/chess_server
```

**По умолчанию** (если `RUST_LOG` **не** задана) — `info`.

### Куда пишутся

**Сервер** — **stderr**. `journalctl` (systemd), `> server.log 2>&1` (ручной запуск), `tee` (в терминал + файл).

**UI-клиент** — **stderr**. `tracing_subscriber::fmt()` **без** `.with_writer(...)` — **stderr**. Для **файла** — **добавить** `tracing_appender` (см. ниже).

**CLI-клиент** — **stderr** (tracing) + **stdout** (`println!`).

### Запись в файл (UI)

`chess_client_ui/Cargo.toml` **уже** содержит `tracing-appender = "0.2"`. В `main.rs`:

```rust
use tracing_subscriber::{layer::SubscriberExt, util::SubscriberInitExt, EnvFilter};

fn main() -> Result<()> {
    let file_appender = tracing_appender::rolling::never(".", "chess_client_ui.log");
    let (non_blocking, _guard) = tracing_appender::non_blocking(file_appender);

    let file_layer = tracing_subscriber::fmt::layer()
        .with_writer(non_blocking)
        .with_ansi(false);

    let stderr_layer = tracing_subscriber::fmt::layer()
        .with_writer(std::io::stderr);

    tracing_subscriber::registry()
        .with(EnvFilter::try_from_default_env().unwrap_or_else(|_| "info".into()))
        .with(file_layer)
        .with(stderr_layer)
        .init();

    tracing::info!("[ui] старт, лог: chess_client_ui.log");

    // ... EventLoop, run_app ...
}
```

**Важно**: `_guard` **не** должен дропаться до конца `main` — иначе `non_blocking` потеряет буфер. `let _guard` **держит** его до конца.

### `sed` **буферизует** — используйте `sed -u`

**Частая** **проблема**: запуск **через** `sed` **для** **меток** — `sed` **буферизует** вывод, **логи** **не** **видны** **сразу**.

```bash
# ПЛОХО: sed буферизует
./target/debug/chess_client_ui 2>&1 | sed 's/^/[client1] /' >> all_clients.log

# ХОРОШО: sed -u (unbuffered)
./target/debug/chess_client_ui 2>&1 | sed -u 's/^/[client1] /' >> all_clients.log
```

**Альтернатива**: `tracing_appender` (см. выше) — **каждый** клиент **свой** файл, **без** `sed`.

## Скрипты запуска

В **корне** проекта — **bash**-скрипты для **быстрого** запуска **нескольких** клиентов в **tmux**.

### `run_all_1x1.sh` — 2 клиента

```bash
#!/bin/bash
SESSION="chess_clients_1x1"

tmux kill-session -t "$SESSION" 2>/dev/null

tmux new-session -d -s "$SESSION" -c "$HOME/Rust"
tmux split-window -h -c "$HOME/Rust"

tmux send-keys -t "$SESSION:0.0" "RUST_BACKTRACE=1 cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.1" "RUST_BACKTRACE=1 cargo run -p chess_client_ui" C-m

echo "tmux-сессия '$SESSION' запущена в фоне (2 клиента)."
echo "Подключиться: tmux attach -t $SESSION"
echo "Закрыть:       tmux kill-session -t $SESSION"
```

### `run_all_2x2.sh` — 4 клиента (сетка 2×2)

```bash
#!/bin/bash
SESSION="chess_clients_2x2"

tmux kill-session -t "$SESSION" 2>/dev/null

tmux new-session -d -s "$SESSION" -c "$HOME/Rust"
tmux split-window -h -c "$HOME/Rust"
tmux select-pane -t 0
tmux split-window -v -c "$HOME/Rust"
tmux select-pane -t 2
tmux split-window -v -c "$HOME/Rust"

tmux send-keys -t "$SESSION:0.0" "cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.2" "cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.1" "cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.3" "cargo run -p chess_client_ui" C-m

echo "tmux-сессия '$SESSION' запущена в фоне (4 клиента, сетка 2×2)."
echo "Подключиться: tmux attach -t $SESSION"
echo "Закрыть:       tmux kill-session -t $SESSION"
```

### Важно: **разные** имена сессий

**Оба** скрипта **начинаются** с `tmux kill-session -t "$SESSION"`. Если **имя** **одинаковое** — **второй** скрипт **убивает** **первого**. **Разные** имена (`chess_clients_1x1`, `chess_clients_2x2`) — **работают** **одновременно**.

```bash
tmux ls
# chess_clients_1x1: 1 windows (created ...)
# chess_clients_2x2: 1 windows (created ...)

tmux attach -t chess_clients_1x1
tmux attach -t chess_clients_2x2
```

### `run_all_2x2_debug.sh` — 4 клиента в debug (с ботом)

```bash
#!/bin/bash
SESSION="chess_clients_2x2_debug"

tmux kill-session -t "$SESSION" 2>/dev/null

tmux new-session -d -s "$SESSION" -c "$HOME/Rust"
tmux split-window -h -c "$HOME/Rust"
tmux select-pane -t 0
tmux split-window -v -c "$HOME/Rust"
tmux select-pane -t 2
tmux split-window -v -c "$HOME/Rust"

tmux send-keys -t "$SESSION:0.0" "RUST_BACKTRACE=1 RUST_LOG=info cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.2" "RUST_BACKTRACE=1 RUST_LOG=info cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.1" "RUST_BACKTRACE=1 RUST_LOG=info cargo run -p chess_client_ui" C-m
tmux send-keys -t "$SESSION:0.3" "RUST_BACKTRACE=1 RUST_LOG=info cargo run -p chess_client_ui" C-m

echo "tmux-сессия '$SESSION' запущена в фоне (4 клиента, debug)."
echo "Подключиться: tmux attach -t $SESSION"
echo "Закрыть:       tmux kill-session -t $SESSION"
```

— `cargo run` **без** `--release` → **debug**-сборка → **бот** **включён** (`#[cfg(debug_assertions)]`).

## Сборка под Windows/macOS

### Windows (MSVC)

```bash
rustup target add x86_64-pc-windows-msvc
cargo build --release --target x86_64-pc-windows-msvc
```

— бинарник: `target/x86_64-pc-windows-msvc/release/chess_client_ui.exe`.

**`winit`** — **без** X11/Wayland, **Win32** через **windows-sys**.

### macOS

```bash
rustup target add x86_64-apple-darwin   # или aarch64-apple-darwin
cargo build --release --target x86_64-apple-darwin
```

— **`winit`** — **Cocoa** через **objc2**.

### Кросс-компиляция с Linux

**Windows** (mingw):

```bash
rustup target add x86_64-pc-windows-gnu
sudo apt install gcc-mingw-w64-x86-64
cargo build --release --target x86_64-pc-windows-gnu
```

**macOS** — **сложно** (нужен **Xcode SDK**), **лучше** — **собрать** **на** **macOS**.

## `.cargo/config.toml`

```toml
[target.x86_64-unknown-linux-musl]
rustflags = ["-C", "target-feature=+crt-static"]

[target.x86_64-pc-windows-msvc]
rustflags = ["-C", "target-feature=+crt-static"]

[target.x86_64-pc-windows-gnu]
rustflags = ["-C", "target-feature=+crt-static"]
```

— **статические** **CRT** (Linux musl, Windows MSVC/GNU). **Портативные** бинарники, **без** системных CRT. **Коммитится** — **часть** проекта, **осознанное** решение.

**Если не хотите навязывать** — **уберите** `.cargo/config.toml` из репозитория, **флаги** — в `README` + **CI**:

```bash
RUSTFLAGS="-C target-feature=+crt-static" cargo build --release
```

## GitHub Actions (CI)

`.github/workflows/release.yml` — **сборка** под **3** OS по **тегу** `v*`:

```yaml
name: Release
on:
  push:
    tags: ['v*']
jobs:
  build:
    strategy:
      matrix:
        include:
          - { os: ubuntu-latest,  target: x86_64-unknown-linux-gnu,  name: linux-x86_64 }
          - { os: windows-latest, target: x86_64-pc-windows-msvc,   name: windows-x86_64 }
          - { os: macos-latest,   target: x86_64-apple-darwin,      name: macos-x86_64 }
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with: { targets: ${{ matrix.target }} }
      - run: cargo build --release --locked -p chess_client_ui --target ${{ matrix.target }}
      - uses: actions/upload-artifact@v4
        with:
          name: chess_client_ui-${{ matrix.name }}
          path: target/${{ matrix.target }}/release/chess_client_ui*
```

**`--locked`** — **обязательно**: гарантирует, что `Cargo.lock` **соответствует** `Cargo.toml`. **CI упадёт**, если кто-то **забыл** обновить lock.

## Проверка

### Тесты

```bash
cargo test --workspace
cargo test --workspace --release
```

— **все** тесты **всех** crate'ов (`chess_logic`, `chess_protocol`, `chess_server`, ...).

### Конкретный crate

```bash
cargo test -p chess_logic
cargo test -p chess_protocol
```

### Линтер

```bash
cargo clippy --workspace --all-targets
cargo fmt --all -- --check
```

— **CI** **рекомендую** **добавить** (`clippy`, `fmt`) — **качество** кода.

## Troubleshooting

| Проблема | Решение |
|---|---|
| `ConnectionLost: сервер закрыл соединение` | **Сервер** **не** **запущен** / **не** **тот** host/port. Запустите сервер **первым** |
| `frame size too big` | `MAX_FRAME` **мал** (1 МиБ → 64 МиБ). **См.** [Network Protocol](Network-Protocol) |
| `sed` **не** **выводит** логи | `sed -u` (**unbuffered**) или `tracing_appender` |
| `NameTaken` при **повторном** «Играть» | **Старое** соединение **не** **освободило** имя. **Фикс** — `writer.abort()` при EOF reader'а (**см.** [Network Protocol](Network-Protocol)) |
| **Клиент** **падает** на **запуске** | **Нет** X11/Wayland (Linux). **Установите** `libx11-dev`, `libwayland-dev` |
| **Долгая** **сборка** release | `lto = "fat"` + `codegen-units = 1` — **медленно**. Для **отладки** — `cargo build` (debug) |
| **Бот** **не** **работает** | **Debug**-сборка (`cargo build`), **не** release (`#[cfg(debug_assertions)]`) |
| **Порт 8080 занят** | **Изменить** в `chess_server/src/main.rs` или **убить** **старый** процесс (`lsof -i :8080`) |

## Быстрый старт (локальная сеть)

**Терминал 1** — сервер:

```bash
cargo run --release -p chess_server
```

**Терминал 2** — клиент 1:

```bash
cargo run --release -p chess_client_ui
```

**Терминал 3** — клиент 2:

```bash
cargo run --release -p chess_client_ui
```

**В UI**:

1. Ввести **имя** (одинаковое **время** + **вариант**).
2. Нажать **«Играть»**.
3. **Оба** клиента → **поиск** → **матч**.
4. Играть.

**Или** — **tmux-скрипт**:

```bash
./run_all_1x1.sh
tmux attach -t chess_clients_1x1
```

## Файлы

| Файл | Что |
|---|---|
| `Cargo.toml` (workspace) | `members`, `[workspace.dependencies]`, `[profile.release]` |
| `.cargo/config.toml` | `crt-static` для Linux musl / Windows MSVC/GNU |
| `run_all_1x1.sh` | 2 клиента в tmux |
| `run_all_2x2.sh` | 4 клиента в tmux (сетка 2×2) |
| `run_all_2x2_debug.sh` | 4 клиента в debug (с ботом) |
| `.github/workflows/release.yml` | CI: сборка под 3 OS по тегу `v*` |

## См. также

- [Сетевая подсистема](Network-Protocol) — TCP, JSON, `MAX_FRAME`, `History` отдельно
- [Графический стек](Graphical-Stack) — `winit` + `tiny-skia` + `softbuffer`
- [Архитектура](Architecture) — разделение ответственности сервер/клиент
- [Режимы игры](Game-Modes) — duel, classic_8x8, team_2v2
- [Troubleshooting](Troubleshooting) — `sed -u`, `MAX_FRAME`, `NameTaken`, ...