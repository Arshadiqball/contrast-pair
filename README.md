# contrast-pair

People shipping text that disappears into the background.

The contrast ratio of the two hex colors is at least 4.5.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/contrast-pair
```

Manual:

```bash
cp -r skills/contrast-pair ~/.claude/skills/contrast-pair
```

## Command

```bash
python skills/contrast-pair/scripts/check.py check skills/contrast-pair/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
