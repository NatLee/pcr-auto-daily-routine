> [!NOTE]
> **This script is no longer needed.** Princess Connect! Re:Dive added a schedule book, 予定帳, that
> does these chores itself: exploration, the normal gacha, dungeons and more, in one go. It arrived in the
> Japanese version on 2022-10-28 ([GameWith's guide to 予定帳](https://gamewith.jp/pricone-re/article/show/370251)).
> The repo stays up for reference and is not maintained.
>
> 已經不需要這個腳本了：遊戲加入了「予定帳」，探索、普通轉蛋、地下城等日常任務可以一次完成（日版 2022-10-28 加入）。這個 repo 只留作參考，不再維護。

# 公主連結 Re:Dive 日常任務自動腳本

**PCR Auto Daily Routine**

<p>
  <a href="https://github.com/NatLee/pcr-auto-daily-routine/actions/workflows/test.yml"><img src="https://github.com/NatLee/pcr-auto-daily-routine/actions/workflows/test.yml/badge.svg" alt="Test"></a>
  <img src="https://img.shields.io/badge/status-retired-lightgrey" alt="Status: retired">
  <img src="https://img.shields.io/badge/python-3.9%E2%80%933.14-3776ab" alt="Python 3.9–3.14">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

A small Windows script that did the daily chores of Princess Connect! Re:Dive (the Traditional Chinese
version) for you: the free normal 10-pull, two exploration runs (EXP and mana), and skipping the
EXTREME V dungeon. The game runs in an Android emulator window; the script looks at the screen, finds
each button by comparing it with small pictures of that button, and clicks it with the mouse, the way you
would. It never touches the game or the emulator itself.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/how-it-works-dark.webp">
  <img src="docs/images/how-it-works-light.webp" alt="The loop: take a screenshot of the desktop with the emulator window, find the button picture on it with OpenCV, click its centre with the mouse, and look again until the button shows up">
</picture>

Take a screenshot, find the button, click it, repeat. The [daily routine](docs/how-it-works.md#the-daily-routine)
has every step drawn out, and [the demo](docs/usage.md#demo) shows it playing.

## Try it

You need Windows, Python 3.9 or newer, and the game in an Android emulator window, at the same size as when
the button pictures were taken ([requirements](docs/usage.md#requirements)).

```bash
git clone https://github.com/NatLee/pcr-auto-daily-routine.git
cd pcr-auto-daily-routine
pip install -r requirements.txt
python main.py                  # the daily routine: free-gachapon, explorer, dungeon
```

Keep your hands off the mouse while it runs: each click moves the cursor.

## Documentation

| Page | What's in it |
|---|---|
| [Install and use](docs/usage.md) | Requirements, commands, settings, demo videos |
| [How it works](docs/how-it-works.md) | The loop and all three daily tasks, step by step |
| [Development](docs/development.md) | Tests, how the pictures are drawn |

## Credits and license

Princess Connect! Re:Dive is a game by Cygames. The button pictures in `img/` and in the diagrams are
cropped from the game's screen and belong to their owners. This project is not affiliated with Cygames or
the game's publishers.

The code is under the [MIT License](LICENSE).
