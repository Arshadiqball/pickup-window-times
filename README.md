# pickup-window-times

Parents giving a caregiver a pickup window.

The later time is after the earlier time.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pickup-window-times
```

Manual:

```bash
cp -r skills/pickup-window-times ~/.claude/skills/pickup-window-times
```

## Command

```bash
python skills/pickup-window-times/scripts/check.py check skills/pickup-window-times/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
