---
name: caption
description: Add 3-word captions to a short-form video and update Trello
---
Usage: /caption <video-path> [trello-card-url]

Given a local video path:
1. Extract audio, transcribe with OpenAI Whisper
2. Rechunk the transcript into 3-word caption segments
3. Burn captions with FFmpeg (bold font, bottom-centre)
4. Save output next to the source as [name]-captioned.mp4
5. If a Trello card URL is given: attach the file and add labels (YouTube Shorts, TikTok, Instagram, LinkedIn)
Report the output path when done.
