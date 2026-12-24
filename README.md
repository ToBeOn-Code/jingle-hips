<div align="center">

# 🔔 Jingle Hips 🔔

**The Christmas handbell show where nobody uses their hands.**

Four very serious musicians. Four bells on their belts. You make them swing.

![Four cartoon bell ringers in plaid vests dance on a Christmas stage under a Jingle Hips sign, with confetti and a cheering crowd](docs/opening.png)

Runs in any modern browser · Computer and phone · Nothing to install · Free

</div>

## 🎄 The show

- **Curtain up:** a drum roll, a spotlight for each ringer, and a dance number to open.
- **Six carols:** Jingle Bells, Deck the Halls, Silent Night, We Wish You a Merry Christmas, Joy to the World and Carol of the Bells.
- **Momentum:** hold a long note, or keep a fast run going, and the bell swings right over the top.
- **Three levels:** Stately, Jolly and Full swing.
- **Your own songs:** write, record or import them, then share them with friends.

![Playing Jingle Bells: notes rise up four lanes to the rings below each ringer, with a streak of 50 in a row](docs/play.png)

## 🎮 How to play

Open `index.html` in a browser. Press a key when its note reaches the ring, and hold the notes that trail a ribbon.

| Ringer | Key | Or |
| --- | :---: | :---: |
| Barnaby | `D` | `←` |
| Lars | `F` | `↓` |
| Dex | `J` | `↑` |
| Nick | `K` | `→` |

On a phone, tap the four lanes. You can change the keys and adjust the timing in **Settings**.

## 🎼 Make your own songs

Choose **Add a song**, then pick a way in:

| | |
| --- | --- |
| **Import a file** | Reads MIDI and MusicXML, finds the tune and adds chords. |
| **Play it on a piano** | Writes the notes on the staff while you play. |
| **Write it on the staff** | Place and drag each note yourself. |
| **Paste a song code** | Adds a song a friend sent you. |

**Share** in the editor gives you a song code to send. Songs and scores are saved in your own browser.

![The sheet music editor, showing Deck the Halls on a staff with a color for each ringer](docs/editor.png)

## 🛠️ For developers

The whole game is one file, [`index.html`](index.html), in plain JavaScript with no build step. The art is drawn on a canvas, and every sound is made in the browser with Web Audio. To host it, put this folder on any static web host.

The **Shared songs** library uses the claude.ai artifact database, so it only works in that version for now. Song codes work everywhere.

## 📜 License and credits

**© 2026 ToBeOn.** You are free to use, change and share this game for noncommercial purposes, under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use is not allowed. If you pass it on, include the license and its copyright notice. This is a summary, and the license text is what counts.

- **Free:** This is a free game made for fun. No ads, no purchases.
- **Music:** The built-in carols are traditional tunes in the public domain, arranged for this game.
- **No affiliation:** A fan-made parody, not affiliated with or endorsed by The Tonight Show, NBC or any performer. All characters are fictional.
- **Shared songs:** Only share music you wrote, have permission to use, or that is in the public domain. By sharing, you let other players download and play it. We may remove any song.
- **Fonts:** The music symbols come from Noto Music, under the [SIL Open Font License](licenses/Noto-Music-OFL.txt). Berkshire Swash and Figtree load from Google Fonts.
