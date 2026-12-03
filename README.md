# keep-vs-cut

People editing a page down.

Keep and cut are copied from the source and do not overlap.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/keep-vs-cut
```

Manual:

```bash
cp -r skills/keep-vs-cut ~/.claude/skills/keep-vs-cut
```

## Command

```bash
python skills/keep-vs-cut/scripts/check.py check skills/keep-vs-cut/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
