---
name: splatchat-meeting-bot
description: Send a Splatchat character into a video meeting (Microsoft Teams, Jitsi and others) as a talking participant. Use when launching a meeting bot, checking avatar_ready, or collecting the recording, notes and deliverables.
---

# Splatchat meeting bot

A Splatchat character joins the meeting as a participant with a face on camera and a voice. Use it when the user wants notes taken, an expert in the room, or their own character on a call they can't attend.

Needs scopes `characters` and `bots`. A default sign-in doesn't include `bots`: ask for it at sign-in, or use an API key from [Workspace](https://splatchat.com/workspace?tab=keys) with both scopes (see `splatchat-connect`).

## Before joining

1. The character must be `avatar_ready`. Call `get_character` and read `avatar_ready` and `training_status`.
2. If it isn't trained yet, call `start_avatar_training` and check `get_avatar_status` until it's ready.
3. Confirm the meeting link, the role, and whether to record.
4. Ask the user before `join_meeting`. A join spends credits and puts an AI in a room with other people.

## Join

Call `join_meeting` with the character id and the meeting link.

- Microsoft Teams and Jitsi work best. Webex, Whereby, Daily, RingCentral Video and GoToMeeting usually work.
- Google Meet and Zoom joins aren't open yet.

Roles:

- `general`, `facilitator` and `expert_advisor` speak in the meeting.
- `notetaker` and `task_assistant` stay quiet until someone addresses them.

Options:

- `record: true` records the meeting. The character announces it on joining.
- `deliverable_type` asks for a document at the end: `meeting_notes`, `investment_memo`, `legal_review`, `financial_summary` or `action_items`.
- Memory from the meeting is off unless the user turns it on: the other people there haven't agreed to it.
- `allow_external_actions` lets the character use the user's connected accounts (email, Slack, CRM) during the meeting. Anyone in the meeting can ask for these, so leave it off unless the user wants it.

Up to five different characters can be in one meeting. The same character can't join twice.

## During and after

- `get_meeting_bot` or `list_meeting_bots` for status: waiting in the lobby, in the call, ended or failed.
- `leave_meeting` takes the character out.
- `get_bot_recording` for the recording and notes, when recording was on.
- `get_bot_deliverables` for the document.

Someone in the meeting may need to admit the character from the lobby. If a join fails, report the bot's status to the user rather than retrying.

## AI disclosure

- The display name is `Name (AI)`, and that can't be turned off.
- Speaking roles say they are an AI in their first turn. Quiet roles say so when first addressed.
- Don't ask a character to pass as a person.
