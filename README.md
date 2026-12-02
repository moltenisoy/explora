# Explora

Modern Windows file explorer built with Python and PySide6.

## Features

- Multi-pane navigation with back/forward/up and address bar
- Dynamic theming (dark/light) with runtime color, font and background overrides
- Twin mode for side-by-side panes with optional synchronized navigation
- Drag and drop between panels
- Context menu with copy, cut, paste, rename, delete, shortcuts and properties
- Windows shell integration (shortcuts, take ownership)

## Requirements

- Python 3.10+ (tested with 3.12)
- Windows (uses Win32 shell APIs)
- PySide6 >= 6.6, < 7

Optional: `pywin32` for shortcut creation via COM (falls back to PowerShell).

## Installation

Using the provided bootstrap script:

```bat
install_dependencies.bat
```

Or manually:

```bash
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Running

```bash
python main.py
```

Or with the virtual environment:

```bat
.venv\Scripts\python.exe main.py
```

## Project structure

- `main.py` - application bootstrap and runtime wiring
- `ui_main.py` - main window UI
- `navigation_controller.py` - view navigation state
- `theme_manager.py` - dynamic QSS theming
- `config_manager.py` - configuration persistence
- `context_menu.py` - file context menu actions
- `file_operations.py` - file system operations
- `drag_drop_manager.py` - drag and drop handling
- `twin_mode.py` - side-by-side pane mode
- `views_manager.py` - view abstractions

## License

No license specified.