---
name: contrast-pair
description: "Computes the WCAG contrast ratio and rejects a pair under 4.5. Use when checking text color, a button label, or a theme token."
license: MIT
---

# Contrast pair

The contrast ratio of the two hex colors is at least 4.5.

This is for People shipping text that disappears into the background. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the text color and the background color as #RRGGBB.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "front": "#112233",
  "back": "#FFFFFF"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show both colors. If the gate fails, pick a darker text or a lighter background. This does not replace a full accessibility audit.

Ask: Ship it, or change it?
