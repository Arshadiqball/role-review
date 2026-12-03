# role-review

People reviewing roles assigned to a workload.

Every role is on the directory list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/role-review
```

Manual:

```bash
cp -r skills/role-review ~/.claude/skills/role-review
```

## Command

```bash
python skills/role-review/scripts/check.py check skills/role-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
