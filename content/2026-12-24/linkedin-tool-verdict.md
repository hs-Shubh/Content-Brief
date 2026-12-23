# LinkedIn: Tool verdict (for Thu 24 Dec)

Pillar: Tool verdict. Source: your build write-up of 31 Oct 2026, https://claude.ai/artifact/FCyWgTTwqG15ST2iUkuUrp

---

A 76 second reel, edited entirely in code by Claude Code and Remotion, cost about $7.70 at API rates.

The render was the easy part. Three failures around it nearly cost more than the edit.

--- fold ---

Remotion lets you write video as React components. On 31 October I gave Claude Code an already cut talking head clip and had it build the rest: text behind the speaker's head, background swaps, captions, 67 sound effect placements. 2,301 frames.

Where it broke:

1. Disk. The full render ran out of space twice. Temporary audio for each sound effect and copied video files filled the drive. The fix was rendering in 3 chunks, linking the video instead of copying it, and mixing audio in FFmpeg.

2. Caption timing. The small Whisper model drifted up to 2 seconds late near the end. The larger model's word timings held, so the small one became a spelling check only.

3. Bugs that stills cannot show. 50 preview stills looked right after fixes. The encoded file still had 4 frames where the speaker had two faces during a fade.

That third one changed how I accept any render from an agent:

Before the render: stills across the timeline, fix, export the same stills again.
After the encode: every frame around each scene change, on the final file.
Then the words: transcribe the export and compare it with the script. Ours matched 236 of 244, and the misses were transcription errors.

One number surprised me. About 98 percent of the tokens were cache reads, the agent rereading its own files and history. They made up half the cost. Fewer fix rounds is the real saving, not shorter prompts.

Verdict: it stays, for reels with a repeatable format. For a one off edit, a normal timeline is less setup.

The honest limits: $7.70 covers the re-edit, not the first cut or setup. My estimate from raw footage is $15 to $25. Remotion also needs a paid licence for larger companies. And no agent did the headphone pass. That is still a person.

What does your agent check on the finished file, not just the preview?

---

## Notes for you
- Confirm the verdict is yours. I inferred "it stays" because your AI growth system page lists Remotion in the team kit. The "one off edit" line is my judgement, so change it if you disagree.
- Every number is from the write-up. The 98 percent is 19,425,497 cache reads out of 19,758,684 tokens. The half is $3.89 of $7.70.
- I could not open Remotion's licence page from this session. Your write-up says free for teams of up to 3. Check it before posting.
- No link in the body. First comment only.
