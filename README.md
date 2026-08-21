# Artemis RGB Keyboard

Unified driver and macOS app for Cosmic Byte Artemis CB-GK-13 RGB keyboard.

## Quick Start

```bash
cd CosmicRGB
uv sync
uv run cosmicrgb
```

## Driver Usage

```python
from cosmic_byte_driver import CosmicByteKeyboard, RGB

with CosmicByteKeyboard() as kb:
    # Solid colors
    kb.solid_color(RGB.red())
    
    # Wave effect  
    kb.wave()
    
    # Pulsing
    kb.breathe(RGB.green())
```

## Tested Models

- ✅ CB-GK-13 (Artemis) - 68 keys
- ✅ CB-GK-37

## License

MIT
