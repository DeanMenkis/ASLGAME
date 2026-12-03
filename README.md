<h1 align="center">ASLGAME</h1>

<p align="center"><b>Learn the ASL alphabet by signing along to music.</b><br>
Your webcam watches your hand. You spell words to the beat, one letter at a time.</p>

<p align="center">
  <img src="docs/play.png" alt="Play: the camera printed in blue and red ink, a fuse ring around the player's hand signing L, the target handshape lit yellow over it, and the words set in type blocks along the bottom" width="100%">
</p>

<p align="center">
  <img src="docs/menu.png" alt="Menu: the song list, a live print of the camera reading the letter L, and the alphabet showing which letters you know" width="49%">
  <img src="docs/results.png" alt="Results: an A grade, the score, the letters to practise, and the words signed without a miss set as a poster" width="49%">
</p>

<p align="center"><sub>Rendered by the game itself over a frame from a play session, with the hand tracked live from that frame.</sub></p>

## What it is

Apps like Duolingo work well for spoken languages but leave out visual ones like American Sign Language. ASLGAME is a rhythm game for fingerspelling: a target handshape appears over your hand, a fuse of ink burns down around it, and you sign the letter before the fuse runs out. Keep a streak going and the screen heats up from two inks to three.

It's built for movement, music and play, in a classroom or at home. Everything runs on your own computer. Nothing is uploaded.

<p align="center">
  <img src="docs/demo.jpg" alt="Three players dancing while one signs letters at the webcam, with the game projected behind them" width="80%"><br>
  <sub>Playing together on an earlier version of the game.</sub>
</p>

Developed for BEC 2026.

## Quick start

### Mac (Apple Silicon, M1 or newer)

Open Terminal, paste this line, and press Return:

```
git clone https://github.com/DeanMenkis/ASLGAME.git ~/ASLGAME && ~/ASLGAME/ASLGAME.command
```

The first run takes a few minutes to set up, then the game opens. Allow camera access when macOS asks. To play again later, double-click `ASLGAME.command` in the `ASLGAME` folder in your home folder.

If macOS asks to install developer tools, click Install, then run the line again.

### Windows (untested)

Open PowerShell, paste this line, and press Return:

```
irm https://github.com/DeanMenkis/ASLGAME/archive/refs/heads/main.zip -OutFile $env:TEMP\aslgame.zip; Expand-Archive $env:TEMP\aslgame.zip $HOME -Force; & $HOME\ASLGAME-main\ASLGAME.bat
```

To play again later, double-click `ASLGAME.bat` in the `ASLGAME-main` folder in your user folder. Windows support hasn't been tested yet; if you try it, please report what happens.

You need a webcam and about 650 MB of free space for Python, the game's libraries (MediaPipe, OpenCV, NumPy, pygame) and the songs. Setup downloads everything the first time it runs.

## How to play

| Mode | What you do |
| --- | --- |
| **Music** | Sign along to a song. Each letter has a fuse a few beats long. Sign it before the fuse runs out and the next letter appears at once. Faster signs score more, and so does a sign that lands on the beat. |
| **Learn** | Untimed. Match each handshape at your own pace. |
| **Recall** | Untimed and harder. Only the letter is shown, so you sign it from memory. |

The game remembers how well you sign each letter. The alphabet in the menu shows which letters you know and which need work. The **Practise** deck deals words that use your weak letters: pick it in Learn or Recall, or press Practise after a song.

All 26 letters are in, including J and Z, which you draw in the air. Timing cues are always visual, so sound is never needed to play.

## Scope and limits

The letter shapes come from a public dataset and haven't been checked by a fluent signer yet. Corrections are very welcome.

This is a learning tool, not a translator. It covers the fingerspelled alphabet only; it doesn't understand word signs, ASL grammar or facial expression. See the [roadmap](docs/ROADMAP.md) for what's next.

## For contributors

These docs are for people and for AI coding assistants such as Claude Code, which read them for project context.

- [How it works](docs/HOW_IT_WORKS.md): start here, a one-minute overview
- [Design](docs/DESIGN.md): the print shop look and the principles behind it
- [Developer notes](docs/DEVELOPING.md): tools, tests, and debug keys
- [Coding standards](docs/CODING_STANDARDS.md) · [Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md)
- [Roadmap](docs/ROADMAP.md) · [Accessibility](docs/ACCESSIBILITY.md) · [Credits](docs/CREDITS.md)

ASLGAME is built by its human team together with Claude Code by Anthropic, which wrote much of the code and docs. Commits Claude worked on carry a `Co-Authored-By: Claude` line, so Claude shows up in the contributor list. See [Credits](docs/CREDITS.md).

## License

The code is under the [MIT License](LICENSE). Songs, the hand tracking model and the letter data keep their own licenses; see [Credits](docs/CREDITS.md).
