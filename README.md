# monthly-close-note

People opening the month close with the open item.

The first sentence uses a word from the priority. One question at most.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/monthly-close-note
```

Manual:

```bash
cp -r skills/monthly-close-note ~/.claude/skills/monthly-close-note
```

## Command

```bash
python skills/monthly-close-note/scripts/check.py check skills/monthly-close-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
