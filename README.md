![EZ2Dancer Respect Edition Vol. 01](docs/respect-vol1.png)

# EZ2Dancer Respect Edition Vol. 01

A DJMAX-inspired take on **EZ2Dancer**, built on StepMania 4.0 alpha 4 for Windows. Play with your hands and feet, or try **Club Air** and use both platforms with just your hands.

**RC1** · Windows x86 · 4:3 and 16:9 · One or two players

[Quick start](#quick-start) · [Screenshots](#screenshots) · [Play modes](#play-modes) · [Controls](#controls) · [Song packs](#song-packs) · [Troubleshooting](#troubleshooting)

## Quick start

1. Download `EZ2Dancer-Respect-Edition-Vol1-Windows-x86.zip` from [Releases](https://github.com/Luffy-Taro2020/ez2dancer_stepmania4/releases).
2. Extract the entire folder somewhere you can save files. Run **`Iniciar EZ2Dancer.exe`**.
3. Wait for the music library scan to finish, then choose **Game Start**.
4. Use <kbd>S</kbd> and <kbd>D</kbd> to browse. Press <kbd>X</kbd> to select a mode and press it again to confirm. Do the same for the song.

**Your first track** is *Say That U* by Ruby Tuesday, from **2nd Move**. All five charts are included, with a banner and a still background. The rest of the music library and the background videos are separate downloads.

## Screenshots

### Club Air

![Club Air gameplay with blue and green notes moving toward eight hand sensors](docs/club-air.jpg)

**One player, two platforms, eight hand sensors.** Blue notes use the upper sensors and green notes use the lower ones. Each group of four lanes corresponds to one platform. There are no foot notes in Club Air.

| Select Mode | Select Music |
| --- | --- |
| ![Club Air selected between Club and Easy](docs/select-mode.jpg) | ![Say That U with the player settings beside the jacket](docs/select-music.jpg) |

### The same song across four more modes

| Easy · 5 lanes | Hard · 5 lanes |
| --- | --- |
| ![Easy gameplay on a single platform](docs/easy.jpg) | ![Hard gameplay on a single platform](docs/hard.jpg) |

| Real · 7 lanes | Club · 10 lanes |
| --- | --- |
| ![Real gameplay with a held note and upper and lower sensors](docs/real.jpg) | ![Club gameplay with foot panels and hand sensors across two platforms](docs/club.jpg) |

### Versus

| Select Music · Player settings | Hard · Two players |
| --- | --- |
| ![Player 1 selects DJMAX Vol1 at ×3 and Player 2 selects K-Pop at ×2](docs/versus-settings.jpg) | ![Two players using different noteskins and scroll speeds in the same song](docs/versus.jpg) |

Player 1 uses **DJMAX Vol1 at ×3** on the left. Player 2 uses **K-Pop at ×2** on the right. The notes scroll at different speeds, but both players follow the same beat.

*Captured in RC1 at 1600 × 900 with Say That U. AutoPlay was enabled for the gameplay screenshots. The release starts in manual play.*

## Play modes

| Mode | Players | What you play |
| --- | --- | --- |
| **Easy** | 1 or 2 | Three foot panels and two upper sensors per player. Start here to learn the layout. |
| **Hard** | 1 or 2 | The same five lanes with more demanding patterns. |
| **Real** | 1 or 2 | All three foot panels and all four hand sensors per player. |
| **Club** | 1 | Ten lanes across two platforms, using hands and feet. |
| **Club Air** | 1 | Eight hand sensors across two platforms. No foot notes. |

**Club Air** uses both sets of controls. Rest your left hand on <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> <kbd>F</kbd> and your right on <kbd>G</kbd> <kbd>H</kbd> <kbd>J</kbd> <kbd>K</kbd>.

## Controls

The blue sensors move the cursor. The rear foot panel confirms your selection.

| Input | Player 1 | Player 2 |
| --- | --- | --- |
| Upper sensors · left / right | <kbd>S</kbd> / <kbd>D</kbd> | <kbd>H</kbd> / <kbd>J</kbd> |
| Lower sensors · left / right | <kbd>A</kbd> / <kbd>F</kbd> | <kbd>G</kbd> / <kbd>K</kbd> |
| Side foot panels · left / right | <kbd>Z</kbd> / <kbd>C</kbd> | <kbd>B</kbd> / <kbd>M</kbd> |
| Rear panel · confirm | <kbd>X</kbd> | <kbd>N</kbd> |
| Back | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

### Change modifiers in Select Music

Each player can change settings independently before confirming a song. Press keys joined by **+** together. Tap keys separated by **→** in order.

| Action | Player 1 | Player 2 |
| --- | --- | --- |
| Next noteskin | S + D | H + J |
| Previous noteskin | A + F | G + K |
| Scroll speed | A → A → A | G → G → G |
| Note visibility | F → F → F | K → K → K |
| Pattern | Z → C → Z → C | B → M → B → M |

**Try ×3 speed** by tapping the lower-left sensor three times to go from ×1 to ×2, then repeating the sequence once. Check the speed on your player panel. The music stays at its original tempo.

- **Speed** cycles through ×1, ×2, ×3 and ×4.
- **Visibility** cycles through Normal, Hidden, Sudden, Blink and Blind.
- **Pattern** cycles through Normal, Flip, Rotate Left, Rotate Right and Random.
- **Noteskins** preview directly on your player panel. Choose DJMAX Vol1, Default, Panic, Stars, Tomato, Turtles, Ztarwarz or K-Pop.

## Song packs

Extract each collection into `Songs`. Keep each chart in the same folder as its audio and artwork. For example, the included track uses this layout.

```text
Songs/
└── 2ndMove/
    ├── logo_folder.png
    └── saythat/
        ├── saythat.sm
        ├── saythat.mp3
        ├── banner_2nd.png
        └── background.png
```

Restart the game or choose **Options → Reload Songs/Courses**. If a track is missing in one mode, check that its `.sm` file includes a chart for that mode.

**Adding video to Say That U?** Install the matching `.sm` from the full pack along with its video. The starter chart only references the still background.

## Troubleshooting

<details>
<summary><strong>The game opens in a small window.</strong></summary>

The first launch detects your graphics adapter. Open **Options → Graphics/Sound Options**, select 4:3 or 16:9, then choose a resolution supported by your display.

</details>

<details>
<summary><strong>Windows reports a side-by-side configuration error or a missing MSVCR80.dll.</strong></summary>

Run `Support/vcredist_x86.exe` or get the [Visual C++ 2005 SP1 x86 Redistributable from Microsoft](https://www.microsoft.com/en-us/download/details.aspx?id=26347). The game is 32-bit, even on 64-bit Windows. Keep the DLLs in their original folders.

</details>

<details>
<summary><strong>The launcher does not open.</strong></summary>

The launcher requires .NET Framework 4.x. You can also start the game directly with `Program/Ez2Dancer Super China.exe`. If an element is missing, extract the complete ZIP again, including empty folders.

</details>

## Credits

Theme and launcher by **Raziel**. Built on **StepMania 4.0 alpha 4** and the **EZ2Dancer SuperChina** build.

See `Support/SuperChina credits.txt` for the original project credits and `Themes/License.txt` for the base theme license.

This is an unofficial fan project. The music, artwork and trademarks belong to their respective owners.
