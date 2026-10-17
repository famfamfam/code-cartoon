# Privacy

code-cartoon is a set of instructions, templates and scripts that run on your computer inside
Claude Code.

- **No data leaves your machine because of this skill**, unless you set up a generative service (below).
  Drawing, rendering, sound synthesis and narration (Piper or the system voice) run locally. There is no
  telemetry, no analytics and no account.
- **Generative services (optional, off by default).** `cartoon gen` works only with keys you put in your
  environment, a project `.env` or `~/.config/code-cartoon/keys.env`. Then it sends what you ask it to
  (a prompt, a picture for `--image`/`--ref`, a voice for `transcribe`, a narration text with the `cloud`
  voice engine) to that service under your account and its terms (Cloudflare Workers AI, fal.ai, or
  an OpenAI-compatible API you name). fal.ai is paid: a call shows its price and is sent only after you
  agree. Keys are never printed, logged or written into a project; results are
  cached in `~/.cache/code-cartoon/gen`. The skill tells Claude never to send photos of real people,
  especially children, and to say before sending your own song, voice or art.
- **Network access** happens only when you install things: `npx` downloads HyperFrames, HyperFrames
  downloads a headless Chrome, `pip` installs Python packages and Piper, and Piper downloads a voice the
  first time you use it.
- **Your photos and drawings** stay in the project folder you choose. The skill tells Claude to treat
  photos of real people, especially children, as private and never to publish or upload them.
- **Your songs, lyrics and stems** (clips to a song) stay in the project folder too: beats, parts and
  lyric timing are computed locally, without any recognition service, unless you run
  `cartoon gen transcribe`, which sends the voice you give it to the speech recognition service.
- **Claude Code itself** sends your conversation to the model provider as usual; that is governed by
  your Claude Code agreement, not by this skill.

Questions: open an issue at https://github.com/famfamfam/code-cartoon/issues.
