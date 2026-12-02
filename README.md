# timeout-ms-lock

People copying a client timeout from the spec.

The timeout number is the one in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/timeout-ms-lock
```

Manual:

```bash
cp -r skills/timeout-ms-lock ~/.claude/skills/timeout-ms-lock
```

## Command

```bash
python skills/timeout-ms-lock/scripts/check.py check skills/timeout-ms-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
