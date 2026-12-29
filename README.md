# reelweave-screen

[日本語](README.ja.md)

Layout and compositing. It decides the place and the time of video, subtitles, and effects, and puts them together into one video.

> This is a rough draft of the requirements. There is no code yet. The overall structure is in [reelweave](https://github.com/sa-kei728/reelweave).

- **How it is built:** layout and effects are our own. Compositing is a wrapper of FFmpeg
- **Use on its own:** to add only subtitles and effects to video that is already cut.

## Data passed on

- **Takes:** the proposed cuts, the list of footage, the clues, the script, the voice, and the areas to keep visible. The proposed cuts alone are enough to run. The others can be missing
- **Gives:** the editing timeline, the composited video, and the subtitle file

The place on the screen, the kind of each effect, and its reason are all in the editing timeline. There is no separate list of the layout and the effects. A person can correct the editing timeline and hand it back, and the compositing reads the same file.

What each kind of data holds, and how times are written, is in [the shape of the data](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) of `reelweave-core` (Japanese).

## Required (rough draft)

1. Never put subtitles or effects over an area that must stay visible.
2. Give a reason for each effect.
3. Keep picture and sound in time.
4. Blur the areas to blur that the list of footage names. People and other things that must not be shown would otherwise stay in the video.
5. When the time of a sentence in the script is outside the proposed cuts, say which sentence it is. Do not drop it silently.

## Not in scope

- Decisions about what to keep.
- Adjusting the quality and the size for publishing.

## Not decided yet

| To decide | How to decide it |
|---|---|
| The kinds of effects | The research "Know-how of videos that people like" |
| The size of text that can be read on a phone | The research "Criteria for layout and encoding" |
| The format to hand to other editors | Decide by trying it with the editor in use |

## Rules for a wrapper

The original tool: FFmpeg

- Do not build again what the original tool has. Add only the decisions about how to adjust it, and the conversion to the data that is passed on.
- Keep a way to hand settings to the original tool as they are.
- Record the version in use, and make it possible to replace the tool with another one.
- Check the terms and the license of the original tool before using it, and write them here.

### The license of FFmpeg

Checked on 2026-12-30 in the documents of FFmpeg, [License and Legal Considerations](https://ffmpeg.org/legal.html) and [LICENSE.md](https://redirect.github.com/FFmpeg/FFmpeg/blob/master/LICENSE.md), and in the [FAQ about the GNU licenses](https://www.gnu.org/licenses/gpl-faq.html). This is our reading, and not legal advice.

- **The license:** LGPL 2.1 or later. When a build uses a part under the GPL, the GPL 2 or later applies to all of FFmpeg.
- **Parts under the GPL:** for example the external libraries `libx264` and `libx265`, and the filters `boxblur`, `delogo`, and `eq`. They are in a build only when it was made with `--enable-gpl`.
- **Using it without passing it on:** the GPL sets no conditions. The license of a program does not, in general, apply to the videos made with it.
- **Builds that nobody may pass on:** those made with `--enable-nonfree`.

So this project does the following:

- Run FFmpeg as a separate program, through its command. Do not link its libraries.
- Do not put FFmpeg into this repository, and do not distribute it. Each user installs it.
- Record the version and the build options that `ffmpeg -version` prints. They show which license applies to that build.

The documents do not settle these points:

- **Patents:** FFmpeg says that it does not know whether it uses patented methods, and names H.264 as an example. It sees little reason to worry in private use, and possible problems in commercial products.
- **Where one program ends:** whether a tool that only runs the command is a separate program is in the end a legal question. The FAQ says that programs that talk through command-line arguments are normally separate.

Check again before distributing FFmpeg together with this project, linking its libraries, or selling a product that contains it.

## Rules to keep

- Depend only on `reelweave-core`. Do not load other features or the settings of the whole.
- Take files in and give files out, so that it also runs on its own.
- Make the tests pass with short footage of both DDR and Pokémon.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
