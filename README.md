# tools

Small single-file HTML tools, in the style of [Simon Willison's tools](https://tools.simonwillison.net) ([why](https://simonwillison.net/2025/Dec/10/html-tools)).

Live at https://ricardogffcouto.github.io/tools/

- [transcribe](https://ricardogffcouto.github.io/tools/transcribe.html): audio or video to a timestamped transcript (Markdown, text, SRT, VTT). Whisper runs in the browser, or uses the OpenAI API with your own key.
- [video-edit](https://ricardogffcouto.github.io/tools/video-edit.html): open a video, pick start and end, speed, mirror and Reel crop (drag it off-centre), and copy the ffmpeg command (or the `video-edit.sh` Docker command). Nothing is uploaded.
- [youtube-clip](https://ricardogffcouto.github.io/tools/youtube-clip.html): paste a YouTube link, choose start and end while watching, and share a link or website embed code that plays only that part.

Rules for adding tools are in [AGENTS.md](AGENTS.md).
