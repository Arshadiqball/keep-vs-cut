---
name: keep-vs-cut
description: "Keep and cut are copied from the source and do not overlap. Use when splitting this list."
license: MIT
---

# Keep versus cut

Keep and cut are copied from the source and do not overlap.

This is for People editing a page down. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the source. Copy lines into keep or cut, not both.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "source": "The total follows the lines. Our journey began.",
  "keep": [
    "The total follows the lines"
  ],
  "cut": [
    "Our journey began"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show keep, then cut.

Ask: Ship it, or change it?
