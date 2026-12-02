---
name: pickup-window-times
description: "Checks a pickup window for time order. Use when telling a daycare or sitter when you will arrive."
license: MIT
---

# Pickup window

The later time is after the earlier time.

This is for Parents giving a caregiver a pickup window. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the entries with clock times in the order they happened.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rows": [
    {
      "at": "15:30",
      "note": "Earliest pickup"
    },
    {
      "at": "16:00",
      "note": "Latest pickup"
    }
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

Show the log in time order.

Ask: Ship it, or change it?
