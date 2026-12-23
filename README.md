# HanziGlow · 汉语学习

[Start learning](https://alumi0918.github.io/hanziglow/) · [Download offline lessons](https://github.com/alumi0918/hanziglow/releases/latest) · [简体中文](README.zh-CN.md)

Learn Mandarin with English prompts, illustrations, Pinyin and audio. The course covers **1,009 cards** across 15 topics, from HSK 1 to HSK 3. No account or API key is required.

[![HanziGlow welcome screen with a moonlit canal](docs/welcome.jpg)](https://alumi0918.github.io/hanziglow/)

## Try a lesson

- Open [Hello](https://alumi0918.github.io/hanziglow/?word=hello) to compare normal and slow speech. Hide the Pinyin and try reading the characters.
- Listen to both examples for [Tomorrow](https://alumi0918.github.io/hanziglow/?word=tomorrow). The full course has 2,018 example sentences and 22 short readings.
- Choose a daily goal in Settings. The star map tracks the words you study. Use Practice to review listening, Pinyin, tones and more.

| Illustrated word card | Your star map |
| --- | --- |
| ![Hello in Mandarin](docs/word.jpg) | ![Star map of the vocabulary](docs/map.jpg) |

## Choose a download

| File | What it includes |
| --- | --- |
| HanziGlow.html | All 1,009 cards in a single offline file |
| HanziGlow-HSK1.html | 300 HSK 1 entries and 9 everyday expressions |
| HanziGlow-HSK2.html | 200 additional HSK 2 entries |
| HanziGlow-HSK3.html | 500 additional HSK 3 entries |
| HanziGlow-web-1.7.3.zip | A static site for self-hosting |

Open the [release page](https://github.com/alumi0918/hanziglow/releases/latest) and choose an HTML file under Assets. Save it to your computer and open it in a browser. For phones, the online version loads media as needed.

Your progress stays in the current browser. Use Profile to export a backup before switching devices or updating offline files. The individual level packs keep separate progress.

## Hosting

This repository contains the built website. Unzip the web package and serve its root over HTTP. For a local preview with Python 3, run `python -m http.server 8080 --bind 127.0.0.1` in that folder and open [localhost](http://127.0.0.1:8080/). Keep the media directories together.

## Mandarin audio

The 4,036 card recordings use CosyVoice V3 Plus. Long Anhuan reads each word, the slow practice and the first example. Long Anyang reads the second example. The introduction, star map narration and eight standalone readings use Qwen3-TTS Serena. The audio and illustrations are generated. Please report any pronunciation issues with the word and example number.

## Credits and licenses

HanziGlow is an independent Mandarin-learning adaptation of [Word Atlas (词光)](https://github.com/designfuchen/word-atlas), maintained by [alumi0918](https://github.com/alumi0918). Thank you to Word Atlas contributors for the original application and interface design.

The [license notice](LICENSE) preserves the MIT terms for Word Atlas code and UI design. It grants no additional rights to HanziGlow-specific contributions.

本仓库保留词光代码及界面设计的 MIT 许可。此声明未另行授权 HanziGlow 新增部分。

**Word Atlas contributors — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**. The 19 [music and sound files](sfx/CREDITS.txt) are unmodified and mixed during playback. HanziGlow’s course content, illustrations and voices are separate from the code license.

[Attribution and scope / 项目声明](NOTICE.md) · [Original Word Atlas MIT license](licenses/Word-Atlas-MIT.txt) · [Libraries and fonts](THIRD_PARTY_NOTICES.txt)

In the app, open Settings → Credits & licenses. These notices are also included in each standalone HTML course.
