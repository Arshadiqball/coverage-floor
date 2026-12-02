# coverage-floor

People comparing coverage with the agreed floor.

The coverage number is at least 80.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/coverage-floor
```

Manual:

```bash
cp -r skills/coverage-floor ~/.claude/skills/coverage-floor
```

## Command

```bash
python skills/coverage-floor/scripts/check.py check skills/coverage-floor/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
