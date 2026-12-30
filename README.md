# Yuhi Desktop

Yuhi is an animated companion for **Windows 10 and 11 (x64)**. She walks across your desktop, climbs window edges and takes a break when she gets tired. Give her a gentle pat or arrange a few windows and watch her find a route across them.

![A simulated window tour showing Yuhi climbing and jumping between three windows](assets/preview.gif)

## Download and run

**Free for personal, non-commercial use.** Please read the [Personal Use License](LICENSE) before downloading. To share Yuhi with a friend, send them the official release link. Please do not send them the ZIP, executable or artwork.

1. Open **Releases** on this repository and download the file ending in `-windows-x64.zip`.
2. Extract the ZIP to a folder you want to keep.
3. Run **Yuhi.exe**. No installer or AI model is required.

The app works offline. Its menus and speech bubbles are in German. To update, quit Yuhi first and keep a copy of your customized `Yuhi.json` if you have one.

## Controls

| Action | How to do it |
| --- | --- |
| Say hello or get Yuhi to stand up | Click her once. |
| Pet her | Move the pointer gently over her head a few times without clicking. |
| Pick her up and throw her | Hold the left mouse button, move the mouse and release. Hold still before releasing to drop her straight down. |
| Open settings | Right-click Yuhi or click her icon in the Windows notification area. |
| Let clicks pass through | Enable **Klicks durchlassen**. Use the tray icon or **Ctrl + Alt + Y** to regain control. |
| Quit | Choose **Yuhi beenden**. |

## Try a window tour

Arrange two or three non-maximized windows like steps on the same monitor. Leave at least one Yuhi-height of space above each window and some room beside it.

Choose **Fenstertour starten** for a tour or **Zielfenster wählen** to pick a destination. Click Yuhi to interrupt the trip. If a route fails, move overlapping windows apart or lower the top window.

## Settings and privacy

Yuhi stays visible over games by default. Some games in exclusive fullscreen can cover her. Try borderless fullscreen, or enable **Bei Vollbild ausblenden** if you prefer to hide her while playing.

Settings, favorite spots and interaction counts are stored locally in `%LOCALAPPDATA%\YuhiDesktop.ini`. To reset them, quit Yuhi and delete that file. If you enabled **Mit Windows starten**, turn it off before moving or deleting the app.

<details>
<summary>Optional profile and local AI comments</summary>

Edit the UTF-8 file `Yuhi.json` next to the executable, then restart Yuhi. Keep the values as simple quoted strings without escape sequences.

| Field | Purpose |
| --- | --- |
| `pace` | Walking speed from 45 to 160. The default is 92. |
| `sprite` | Optional PNG filename in the same folder. Use your own artwork on an 8 × 18 grid of 192 × 208 pixel cells. The built-in artwork is used by default. |
| `personality` | A short character description for local comments. |
| `model` | Name of an installed Ollama model. Leave it empty to keep local AI comments disabled. |

Only when you configure a model and choose **Lokaler Kommentar** does the app send the character description and two interaction counts to the local Ollama service at `127.0.0.1:11434`. Windows speech output is optional and disabled by default.

</details>

## License

Copyright © 2026 Darrenefecto. All rights reserved.

You may share your own non-commercial screenshots, videos and streams of Yuhi in use. Redistribution of the application or its assets requires prior written permission, subject to the exceptions in the [license](LICENSE).
