---
title: "Recruitment: only whispers about the guild"
tags: [task]
status: 3 - To do
priority: p3
effort: S
updated: 2026-12-08
---

# Recruitment: only whispers about the guild

1.6.0 brought over "whispers after a post land in Recruitment as Talking" from the Forever port. Forever 0.2.9 narrowed
it (2026-11-22): a recruiter who runs dungeons is whispered for groups too ("inv", "can I join?"), and those landed in
Recruitment. `RecruitMessage.IsAboutGuild(text)` lets a whisper add its sender only when it says guild, recruit, apply
/ application, ginv / g inv / gi, or the guild's name. `dev` has no `IsAboutGuild` yet.

Forever's other 0.2.9 fix (the hidden realm, Forever build 1.60.1.71037) is Forever-only: leave it out.

## Done when

`IsAboutGuild` and its test case (`tests/recruit/test_recruit_message.py`,
`a_whisper_after_a_post_adds_them_to_recruitment`) are on `dev`, checked against 1.5.5's recruitment code, and the
baseline is still 0 failed.
