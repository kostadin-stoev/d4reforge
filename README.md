# D4Reforge

Shows which of your Diablo IV items are better than what you wear, and what to do with them: put them on, change a stat, temper, imprint, or use the Cube. It goes by a build guide you pick, and draws everything right in the game.

**[Download D4Reforge](https://github.com/kostadin-stoev/d4reforge/releases/latest/download/D4Reforge-Setup.exe)** for Windows 11. Windows 10 may work, but nobody has tried it.

Made by a player. It isn't made by Blizzard or connected with them.

## Start

1. Open the downloaded file. Windows warns about an unknown publisher, because the file isn't signed with a paid certificate: **More info**, then **Run anyway**.
2. Pick your build and its version, and do the two things it asks for: one file in Diablo's folder, and two settings under Accessibility. Then start Diablo again.
3. Open your stash and point at every item with an outline, tab by tab.
4. Point at anything you wear or own, and a panel beside it says what to do. A red triangle on an item means it costs you a lot of damage or toughness. The **D4Reforge** button under your character opens the menu.

A piece you crafted on looks the same as before, so point at it once more and the advice follows. To have everything you carry and wear read again, open your inventory and click **Scan** in the menu. With Auto Mode on, the tool points at those slots itself.

At a craftsman, point at the piece you are working on: a card at the top of the screen says what to change and what to stop at. You can drag it out of the way.

Diablo has to be in English and in Windowed (Fullscreen) mode, with Font Scale on Medium. Any wide screen from 1280 x 720 to 4K should work, also 21:9, at any Windows scaling. Only 2560 x 1600 and 1920 x 1080 were really played on: the other sizes were checked on pictures redrawn for them. A screen that isn't wide (4:3, 5:4) or is wider than 21:9 is refused, and the tool says so.

While D4Reforge runs, Diablo stays quiet. When it doesn't, Diablo reads its menus out loud: turn **Use Screen Reader** off if you play without it.

## Updates

They come by themselves while you aren't in the game. If you can't wait: **Update** in the menu, or right-click the cube next to the Windows clock and **Check for Updates**. That's the only thing D4Reforge uses the internet for, and it sends nothing about you or your items.

## What it does to your game

It looks at the game's window and listens to the text Diablo gives to screen readers. It doesn't read the game's memory, and it never sells, drops, moves or equips anything.

To find its own mistakes it keeps a log and a record of your last 30 visits to the stash in `%LOCALAPPDATA%\d4reforge`: which slots were filled, where the pointer was, what Diablo read out and what you clicked in D4Reforge. No pictures, and none of it leaves your PC.

**Auto Mode and marking items are off until you turn them on.** They move your mouse, click your stash tabs and press a key. That's against Blizzard's rules: your account could be suspended or closed for using them.

## Remove it

Uninstall it in Windows' settings, under Apps. Your items stay in `%LOCALAPPDATA%\d4reforge` until you delete that folder.

## Other people's work in it

Python, Qt and PySide6 (LGPL), OpenCV, NumPy, windows-capture, Velopack, NVDA's controller client (LGPL 2.1), and the fonts PT Serif and Cinzel (OFL). The icon is the Horadric Cube of Diablo II, which is Blizzard's picture. Their licences are in the program's folder, `%LOCALAPPDATA%\D4ReforgeApp\current`. The guides that come with it follow [Mobalytics](https://mobalytics.gg/diablo-4) and [Maxroll](https://maxroll.gg/d4), and each one names its page.

Diablo IV is a trademark of Blizzard Entertainment.
