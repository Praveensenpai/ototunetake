# CODEBASE.md: ototunetake Semantic Digest

> **Notice**: AI-optimized semantic index. Do not write narrative prose. Keep token density high.

## 1. System Topology & Data Flow
```text
Entrypoint ──> CLI/Parser ──> Domain Logic ──> Infra/IO
```

## 2. Global Constraints & Architecture Patterns
- **Primary Language**: Rust 2021 edition
- **Architectural Paradigm**: Role-based (domain/, infra/, api/cli/, tui/)
- **Hard Constraints**: <400 lines/file, <60 lines/fn, zero production unwrap(), 0 warnings.
- **Target Distribution**: Linux x86_64 standalone binary

## 3. Module & Interface Skeleton

### `src/cli/args.rs` (Role: cli, Lines: 42)
- **Responsibility**: Core cli logic in src/cli/args.rs
- **Imports**: use clap :: Parser , use std :: path :: PathBuf 
- **Types & Enums**:
  ```rust
  pub struct CliArgs
  ```

### `src/cli.rs` (Role: cli, Lines: 3)
- **Responsibility**: Core cli logic in src/cli.rs
- **Imports**: pub use args :: CliArgs 

### `src/domain/config.rs` (Role: domain, Lines: 87)
- **Responsibility**: Core domain logic in src/domain/config.rs
- **Imports**: use serde :: { Deserialize , Serialize } , use std :: path :: PathBuf 
- **Types & Enums**:
  ```rust
  pub enum PlaybackPreset
  pub struct AppConfig
  ```
- **Public Functions & Signatures**:
  ```rust
  fn name (& self) -> & 'static str
  fn cycle (& self) -> Self
  ```

### `src/domain/playlist.rs` (Role: domain, Lines: 85)
- **Responsibility**: Core domain logic in src/domain/playlist.rs
- **Imports**: use crate :: domain :: sentence :: { CardStatus , Sentence } , use serde :: { Deserialize , Serialize } 
- **Types & Enums**:
  ```rust
  pub enum PlaylistFilter
  pub struct Playlist
  ```
- **Public Functions & Signatures**:
  ```rust
  fn name (& self) -> String
  fn matches (& self , sentence : & Sentence) -> bool
  fn new (name : impl Into < String > , filter : PlaylistFilter) -> Self
  fn apply (& self , pool : & [Sentence]) -> Vec < Sentence >
  ```

### `src/domain/sentence.rs` (Role: domain, Lines: 51)
- **Responsibility**: Core domain logic in src/domain/sentence.rs
- **Imports**: use serde :: { Deserialize , Serialize } , use std :: path :: PathBuf 
- **Types & Enums**:
  ```rust
  pub enum CardStatus
  pub struct Sentence
  ```
- **Public Functions & Signatures**:
  ```rust
  fn as_str (& self) -> & 'static str
  fn display_tags (& self) -> String
  ```

### `src/domain/stats.rs` (Role: domain, Lines: 56)
- **Responsibility**: Core domain logic in src/domain/stats.rs
- **Imports**: use chrono :: Local , use serde :: { Deserialize , Serialize } 
- **Types & Enums**:
  ```rust
  pub struct PracticeStats
  ```
- **Public Functions & Signatures**:
  ```rust
  fn check_day_rollover (& mut self)
  fn record_playback (& mut self , duration_secs : f64 , is_shadow : bool)
  fn record_sentence_completed (& mut self)
  ```

### `src/domain.rs` (Role: domain, Lines: 9)
- **Responsibility**: Core domain logic in src/domain.rs
- **Imports**: pub use config :: { AppConfig , PlaybackPreset } , pub use playlist :: { Playlist , PlaylistFilter } , pub use sentence :: { CardStatus , Sentence } , pub use stats :: PracticeStats 

### `src/engine/phase.rs` (Role: general, Lines: 132)
- **Responsibility**: Core general logic in src/engine/phase.rs
- **Imports**: use std :: time :: { Duration , Instant } 
- **Types & Enums**:
  ```rust
  pub enum PlaybackStatus
  pub enum ShadowLoopPhase
  ```
- **Public Functions & Signatures**:
  ```rust
  fn pause_countdown (self) -> Self
  fn resume_from_paused (self) -> Self
  ```

### `src/engine/player.rs` (Role: general, Lines: 363)
- **Responsibility**: Core general logic in src/engine/player.rs
- **Imports**: use crate :: domain :: config :: { AppConfig , PlaybackPreset } , use crate :: domain :: stats :: PracticeStats , pub use crate :: engine :: phase :: { PlaybackStatus , ShadowLoopPhase } , use crate :: engine :: queue :: SentenceQueue , use crate :: error :: Result , use crate :: infra :: audio :: AudioEngine , use std :: time :: { Duration , Instant } 
- **Types & Enums**:
  ```rust
  pub struct ShadowPlayer
  ```
- **Public Functions & Signatures**:
  ```rust
  fn new (audio : AudioEngine , config : AppConfig) -> Self
  fn phase (& self) -> & ShadowLoopPhase
  fn status (& self) -> PlaybackStatus
  fn current_repetition (& self) -> u32
  fn play_current (& mut self , queue : & mut SentenceQueue) -> Result < () >
  fn play_reference (& mut self , repetition : u32 , queue : & mut SentenceQueue) -> Result < () >
  fn toggle_play (& mut self , queue : & mut SentenceQueue) -> Result < () >
  fn replay (& mut self , queue : & mut SentenceQueue) -> Result < () >
  fn next (& mut self , queue : & mut SentenceQueue) -> Result < () >
  fn previous (& mut self , queue : & mut SentenceQueue) -> Result < () >
  fn stop (& mut self)
  fn tick (& mut self , queue : & mut SentenceQueue , stats : & mut PracticeStats) -> Result < () >
  fn effective_echo_gap (& self) -> Duration
  fn config (& self) -> & AppConfig
  fn config_mut (& mut self) -> & mut AppConfig
  fn audio (& self) -> & AudioEngine
  fn audio_mut (& mut self) -> & mut AudioEngine
  ```

### `src/engine/queue.rs` (Role: general, Lines: 161)
- **Responsibility**: Core general logic in src/engine/queue.rs
- **Imports**: use crate :: domain :: playlist :: PlaylistFilter , use crate :: domain :: sentence :: Sentence , use rand :: seq :: SliceRandom , use rand :: thread_rng 
- **Types & Enums**:
  ```rust
  pub struct SentenceQueue
  ```
- **Public Functions & Signatures**:
  ```rust
  fn new (pool : Vec < Sentence >) -> Self
  fn current (& self) -> Option < & Sentence >
  fn current_mut (& mut self) -> Option < & mut Sentence >
  fn advance (& mut self) -> Option < & Sentence >
  fn previous (& mut self) -> Option < & Sentence >
  fn jump_to (& mut self , index : usize) -> Option < & Sentence >
  fn toggle_shuffle (& mut self)
  fn is_shuffled (& self) -> bool
  fn set_filter (& mut self , filter : PlaylistFilter)
  fn active_filter (& self) -> & PlaylistFilter
  fn reapply_filter (& mut self)
  fn upcoming (& self , limit : usize) -> Vec < & Sentence >
  fn remove_at (& mut self , index : usize) -> Option < Sentence >
  fn cursor (& self) -> usize
  fn total (& self) -> usize
  fn is_empty (& self) -> bool
  fn pool (& self) -> & [Sentence]
  fn active_sentences (& self) -> & [Sentence]
  ```

### `src/engine.rs` (Role: general, Lines: 7)
- **Responsibility**: Core general logic in src/engine.rs
- **Imports**: pub use phase :: { PlaybackStatus , ShadowLoopPhase } , pub use player :: ShadowPlayer , pub use queue :: SentenceQueue 

### `src/error.rs` (Role: general, Lines: 31)
- **Responsibility**: Core general logic in src/error.rs
- **Imports**: use std :: path :: PathBuf , use thiserror :: Error 
- **Types & Enums**:
  ```rust
  pub enum AppError
  ```

### `src/infra/anki.rs` (Role: infra, Lines: 283)
- **Responsibility**: Core infra logic in src/infra/anki.rs
- **Imports**: use crate :: domain :: sentence :: { CardStatus , Sentence } , use crate :: error :: { AppError , Result } , use rusqlite :: { Connection , OpenFlags } , use std :: collections :: HashMap , use std :: fs , use std :: path :: { Path , PathBuf } 
- **Types & Enums**:
  ```rust
  pub struct AnkiPaths
  pub struct AnkiScanner
  ```
- **Public Functions & Signatures**:
  ```rust
  fn locate_default_paths () -> Result < AnkiPaths >
  fn open_read_only (db_path : & Path) -> Result < Connection >
  fn load_fields_map (conn : & Connection) -> Result < HashMap < i64 , HashMap < usize , String > > >
  fn load_latest_reviews (conn : & Connection) -> Result < HashMap < i64 , i64 > >
  fn scan_reviewed_sentences (paths : & AnkiPaths) -> Result < Vec < Sentence > >
  ```

### `src/infra/audio.rs` (Role: infra, Lines: 241)
- **Responsibility**: Core infra logic in src/infra/audio.rs
- **Imports**: use crate :: error :: { AppError , Result } , use rodio :: { Decoder , OutputStream , OutputStreamHandle , Sink } , use std :: fs :: File , use std :: io :: { BufReader , Cursor , Read , Seek , SeekFrom } , use std :: path :: { Path , PathBuf } , use std :: process :: Command , use std :: sync :: atomic :: { AtomicBool , Ordering } , use std :: sync :: Arc , use std :: time :: { Duration , Instant } 
- **Types & Enums**:
  ```rust
  pub enum AudioReader
  pub struct AudioEngine
  ```
- **Public Functions & Signatures**:
  ```rust
  fn try_new () -> Result < Self >
  fn play_file (& mut self , path : & Path) -> Result < () >
  fn toggle_pause (& mut self)
  fn is_playing (& self) -> bool
  fn is_paused (& self) -> bool
  fn is_done (& self) -> bool
  fn stop (& mut self)
  fn set_volume (& mut self , vol : f32)
  fn volume (& self) -> f32
  fn duration (& self) -> Duration
  fn progress_ratio (& self) -> f64
  fn elapsed (& self) -> Duration
  ```

### `src/infra/storage.rs` (Role: infra, Lines: 102)
- **Responsibility**: Core infra logic in src/infra/storage.rs
- **Imports**: use crate :: domain :: config :: AppConfig , use crate :: domain :: stats :: PracticeStats , use crate :: error :: Result , use directories :: ProjectDirs , use serde :: { Deserialize , Serialize } , use std :: fs :: { self , File } , use std :: io :: BufReader , use std :: path :: PathBuf 
- **Types & Enums**:
  ```rust
  pub struct SessionState
  pub struct AppStorage
  ```
- **Public Functions & Signatures**:
  ```rust
  fn new () -> Result < Self >
  fn load_config (& self) -> AppConfig
  fn save_config (& self , config : & AppConfig) -> Result < () >
  fn load_stats (& self) -> PracticeStats
  fn save_stats (& self , stats : & PracticeStats) -> Result < () >
  fn load_session (& self) -> SessionState
  fn save_session (& self , session : & SessionState) -> Result < () >
  ```

### `src/infra.rs` (Role: infra, Lines: 7)
- **Responsibility**: Core infra logic in src/infra.rs
- **Imports**: pub use anki :: AnkiScanner , pub use audio :: AudioEngine , pub use storage :: AppStorage 

### `src/input.rs` (Role: general, Lines: 301)
- **Responsibility**: Core general logic in src/input.rs
- **Imports**: use crate :: domain :: config :: PlaybackPreset , use crate :: domain :: playlist :: PlaylistFilter , use crate :: engine :: player :: ShadowPlayer , use crate :: engine :: queue :: SentenceQueue , use crate :: error :: Result , use crate :: ui :: UiState , use crossterm :: event :: { self , KeyCode , KeyModifiers } 
- **Public Functions & Signatures**:
  ```rust
  fn handle_key_event (key : event :: KeyEvent , player : & mut ShadowPlayer , queue : & mut SentenceQueue , ui_state : & mut UiState ,) -> Result < bool >
  fn handle_search_key (key : event :: KeyEvent , queue : & mut SentenceQueue , ui_state : & mut UiState ,) -> Result < bool >
  fn handle_playlist_key (key : event :: KeyEvent , queue : & mut SentenceQueue , ui_state : & mut UiState ,) -> Result < bool >
  ```

### `src/lib.rs` (Role: general, Lines: 7)
- **Responsibility**: Core general logic in src/lib.rs

### `src/main.rs` (Role: general, Lines: 256)
- **Responsibility**: Core general logic in src/main.rs
- **Imports**: use clap :: Parser , use crossterm :: { event :: { self , DisableMouseCapture , EnableMouseCapture , Event } , execute , terminal :: { disable_raw_mode , enable_raw_mode , EnterAlternateScreen , LeaveAlternateScreen } , } , use ototunetake :: cli :: CliArgs , use ototunetake :: domain :: config :: { AppConfig , PlaybackPreset } , use ototunetake :: domain :: playlist :: PlaylistFilter , use ototunetake :: engine :: player :: ShadowPlayer , use ototunetake :: engine :: queue :: SentenceQueue , use ototunetake :: error :: { AppError , Result } , use ototunetake :: infra :: anki :: { AnkiPaths , AnkiScanner } , use ototunetake :: infra :: audio :: AudioEngine , use ototunetake :: infra :: storage :: { AppStorage , SessionState } , use ototunetake :: input , use ototunetake :: ui :: { self , UiState } , use ratatui :: { backend :: CrosstermBackend , Terminal } , use std :: collections :: HashSet , use std :: io , use std :: time :: Duration 

### `src/ui/header.rs` (Role: tui, Lines: 201)
- **Responsibility**: Core tui logic in src/ui/header.rs
- **Imports**: use crate :: domain :: config :: PlaybackPreset , use crate :: domain :: stats :: PracticeStats , use crate :: engine :: player :: { PlaybackStatus , ShadowPlayer } , use crate :: engine :: queue :: SentenceQueue , use crate :: ui :: theme :: Theme , use ratatui :: { layout :: { Constraint , Direction , Layout , Rect } , style :: { Color , Modifier , Style } , text :: { Line , Span } , widgets :: { Block , BorderType , Borders , Paragraph } , Frame , } 
- **Public Functions & Signatures**:
  ```rust
  fn render_header (frame : & mut Frame , player : & ShadowPlayer , queue : & SentenceQueue , stats : & PracticeStats , area : Rect ,)
  ```

### `src/ui/layout.rs` (Role: tui, Lines: 69)
- **Responsibility**: Core tui logic in src/ui/layout.rs
- **Imports**: use crate :: ui :: theme :: Theme , use crate :: ui :: UiState , use ratatui :: { layout :: { Constraint , Direction , Layout , Rect } , style :: Style , text :: { Line , Span } , widgets :: Paragraph , Frame , } 
- **Public Functions & Signatures**:
  ```rust
  fn create_main_layout (area : Rect) -> Vec < Rect >
  fn render_footer (frame : & mut Frame , ui_state : & UiState , area : Rect)
  ```

### `src/ui/modals.rs` (Role: tui, Lines: 275)
- **Responsibility**: Core tui logic in src/ui/modals.rs
- **Imports**: use crate :: ui :: theme :: Theme , use crate :: ui :: UiState , use ratatui :: { layout :: { Alignment , Constraint , Direction , Layout , Rect } , style :: { Modifier , Style } , text :: { Line , Span } , widgets :: { Block , BorderType , Borders , Clear , List , ListItem , Paragraph , Wrap } , Frame , } 
- **Public Functions & Signatures**:
  ```rust
  fn render_help_modal (frame : & mut Frame)
  fn render_playlist_modal (frame : & mut Frame , ui_state : & UiState)
  fn render_search_modal (frame : & mut Frame , ui_state : & UiState)
  ```

### `src/ui/player_card.rs` (Role: tui, Lines: 321)
- **Responsibility**: Core tui logic in src/ui/player_card.rs
- **Imports**: use crate :: domain :: config :: { AppConfig , PlaybackPreset } , use crate :: engine :: player :: { ShadowLoopPhase , ShadowPlayer } , use crate :: engine :: queue :: SentenceQueue , use crate :: ui :: theme :: Theme , use ratatui :: { layout :: { Alignment , Constraint , Direction , Layout , Rect } , style :: { Color , Modifier , Style } , text :: { Line , Span } , widgets :: { Block , BorderType , Borders , Gauge , Paragraph , Wrap } , Frame , } 
- **Public Functions & Signatures**:
  ```rust
  fn render_player_card (frame : & mut Frame , player : & ShadowPlayer , queue : & SentenceQueue , config : & AppConfig , area : Rect ,)
  ```

### `src/ui/queue_view.rs` (Role: tui, Lines: 79)
- **Responsibility**: Core tui logic in src/ui/queue_view.rs
- **Imports**: use crate :: domain :: sentence :: Sentence , use crate :: engine :: queue :: SentenceQueue , use crate :: ui :: theme :: Theme , use ratatui :: { style :: { Modifier , Style } , text :: { Line , Span } , widgets :: { Block , BorderType , Borders , List , ListItem } , Frame , } 
- **Public Functions & Signatures**:
  ```rust
  fn render_queue_view (frame : & mut Frame , queue : & SentenceQueue , area : ratatui :: layout :: Rect)
  ```

### `src/ui/theme.rs` (Role: tui, Lines: 13)
- **Responsibility**: Core tui logic in src/ui/theme.rs
- **Imports**: use ratatui :: style :: Color 
- **Types & Enums**:
  ```rust
  pub struct Theme
  ```

### `src/ui.rs` (Role: tui, Lines: 81)
- **Responsibility**: Core tui logic in src/ui.rs
- **Imports**: use crate :: domain :: config :: AppConfig , use crate :: domain :: playlist :: PlaylistFilter , use crate :: domain :: stats :: PracticeStats , use crate :: engine :: player :: ShadowPlayer , use crate :: engine :: queue :: SentenceQueue , use ratatui :: Frame 
- **Types & Enums**:
  ```rust
  pub struct UiState
  ```
- **Public Functions & Signatures**:
  ```rust
  fn set_status (& mut self , msg : impl Into < String >)
  fn current_status (& self) -> Option < & str >
  fn render_app (frame : & mut Frame , player : & ShadowPlayer , queue : & SentenceQueue , stats : & PracticeStats , config : & AppConfig , ui_state : & UiState ,)
  ```

## 4. Execution Lifecycle Trace
1. **Startup**: Entrypoint parses CLI flags & dispatches command.
2. **Execution**: Core domain logic processes inputs and evaluates rules.
3. **Persistence / I/O**: Domain logic calls infra for disk/terminal I/O.
4. **Exit**: Graceful termination with standard exit codes.

## 5. Build, Test & Lint Gates (Not Runtime Verification)
```bash
cargo build --release --target x86_64-unknown-linux-gnu
cargo test --all-targets
cargo clippy --all-targets -- -D warnings && cargo fmt --check
# Gates only; verify changed behavior by running the app/binary/UI.
```
