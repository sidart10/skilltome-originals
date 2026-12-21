---
name: podcast-episode-producer
description: Turns raw episode transcripts into accurate show notes, timestamped chapters, concise episode summaries, quote pulls, and publish checklists.
---

# Podcast Episode Producer

Use this skill after recording an interview, roundtable, or solo audio episode to prepare clean, accurate listener notes and promotion drafts without inventing details.

## Production Workflow
1. Read the full timestamped transcript once to capture guest names, company spellings, books/links mentioned, and the episode's central takeaway.
2. Write a 2–3 sentence episode summary explaining **who should listen** and **what specific insight they leave with** (no clickbait filler).
3. Extract 6–12 chronological chapter markers formatted cleanly (`MM:SS` or `HH:MM:SS`) anchored to real topic shifts in the transcript.
4. Pull 3–5 verbatim quotable moments with exact timestamps so the editor can cut audio/video clips quickly.
5. Compile every referenced tool, study, person, or link into a clean `Resources Mentioned` list, marking any unclear spelling for host verification.

## Show Notes Output Template
```markdown
## Episode Title (max 65 chars)
[2-sentence listener value summary]

### Chapters
- 00:00 Opening question and context
- 04:18 First concrete story or framework
- 19:45 Biggest mistake listeners can avoid
- 34:10 Closing takeaway and next steps

### Verbatim Highlights
- `[12:34]` "Exact quote from transcript." — Speaker Name

### Resources Mentioned
- [Item Name] — verify URL before publishing
```

## Quality Checklist
- [ ] All guest names, titles, and proper nouns verified against transcript/notes
- [ ] Every chapter timestamp matches an actual topic change in the source
- [ ] Quotes reproduced verbatim with zero altered numbers
- [ ] Audio export target checked (-16 LUFS mono / -14 LUFS stereo, true peak <= -1 dBTP)
