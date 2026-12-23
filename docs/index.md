# Unicode Small Caps, Superscript & Subscript Reference

Plain-text social bios, Discord channels, and terminal banners cannot load CSS `font-variant: small-caps`. Instead, generators map ASCII letters onto dedicated Unicode codepoints — with a few important gaps in the Unicode Standard.

## Key Missing-Glyph Caveats

| Style | Missing ASCII Letters in Unicode | Recommended Fallback |
|---|---|---|
| **Small Caps** | `x` (no dedicated Latin letter small capital X; `q` uses `ꞯ` U+A7AF which has uneven font support) | Highlight unsupported glyphs before copying so users avoid tofu boxes (`□`) |
| **Superscript** | `q` (no standard modifier letter small `q`) | Warn user or keep regular `q` |
| **Subscript** | `b, c, d, f, g, q, w, y, z` | Warn clearly instead of silently mixing unrelated symbols |

## Quick Python Mapping Helper

```python
SMALL_CAPS = str.maketrans(
    "abcdefghijklmnoprstuvwyz",
    "ᴀʙᴄᴅᴇꜰɢʜɪᴊᴋʟᴍɴᴏᴘʀꜱᴛᴜᴠᴡʏᴢ",
)

def to_small_caps(text: str) -> str:
    return text.lower().translate(SMALL_CAPS)
```

## Live Browser Converter & Discord Formatter

For instant Unicode small caps, superscript, subscript (with live missing-character warnings) plus native Discord `-#` small-text formatting, try **[Small Text Studio](https://bestsmalltext.online/)**.
