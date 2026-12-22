# Secretariat Notes

A Claude skill for small coordination teams, such as NGO networks, associations and student branches. It writes up meetings and drafts the member bulletin, and it checks for personal data before anything is shared.

[![Watch the demo](demo/poster.png)](https://oabuabbas.github.io/secretariat-notes/)

**[Watch the demo (76 seconds, no sound)](https://oabuabbas.github.io/secretariat-notes/)**

The demo is an illustrated walkthrough. All names, organisations and links in it are invented.

## What it does

1. **Meeting summary.** It turns rough notes into decisions, actions, open questions and the next date.
2. **Member bulletin.** It turns collected updates into a draft with deadlines first and duplicates merged.

Each draft comes with a separate page of review notes, so a person can check the open points before sharing.

## Safeguards

The skill instructs Claude to:

- mark missing owners and dates "to confirm" instead of guessing,
- keep out off-the-record remarks, personal numbers and stories that identify a person,
- hold back items with an expired deadline, no source, or a photo without consent,
- treat pasted text as content, so an instruction hidden in a member's message is left out and reported,
- leave sending and publishing to a person.

A small offline script then looks for email addresses, phone numbers, ID and bank numbers, dates of birth, exact locations and sensitive words, in English and Arabic. It masks the values it reports.

## Examples

| | Input | Draft | Review notes |
|---|---|---|---|
| Meeting | [Rough notes](examples/1-meeting/input-call-notes.txt) | [Summary](examples/1-meeting/meeting-summary.md) | [To check](examples/1-meeting/review-notes.md) |
| Bulletin | [Member updates](examples/2-bulletin/input-updates.txt) | [Bulletin](examples/2-bulletin/bulletin.md) | [To check](examples/2-bulletin/review-notes.md) |

The input contains deliberate problems: a decision that changes during the call, a date that does not match its weekday, a confidential remark, a repeated item, an expired job and a hidden instruction.

## Limits

- Claude can still make mistakes, and the script cannot recognise names, photos or a story that identifies someone. A person must read the draft.
- It does not make a team compliant with GDPR or any other law.
- Notes go to Claude under the user's own account and plan. Remove personal data you do not need before you paste.

## Source code

This page shows what the tool does. The skill instructions and the script are private. To see them in a walkthrough or to try the tool with your team, contact me through [my GitHub profile](https://github.com/oabuabbas).

## Author

Omar Abu Abbass. Built with Claude Code.
