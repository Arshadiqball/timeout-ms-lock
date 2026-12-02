---
name: timeout-ms-lock
description: "Checks that the timeout is the number in the spec. Use when writing a client timeout or a gateway timeout."
license: MIT
---

# Timeout milliseconds

The timeout number is the one in the spec.

This is for People copying a client timeout from the spec. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "spec client timeout 800",
  "anchor": "client timeout",
  "draft": "Set the client timeout to 800."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
