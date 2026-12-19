# Lantern Lake

An animated pixel-art wallpaper for [Lively Wallpaper](https://www.rocksdanister.com/lively/) on Windows: a cabin on a quiet lake, a small character in a grey beanie, and his cat.

![The character's eleven poses](docs/poses.png)

## What happens on the dock

He changes pose every two and a half minutes, and walks, sits down and puts things away in between. Click him for a reaction:

| Pose | Click him and... |
| --- | --- |
| Standing | he skips a pebble across the lake |
| Warm drink | he takes a sip |
| Cat on his lap | he makes a fuss of it |
| Stargazing | a very bright shooting star crosses the whole sky |
| Telescope | a constellation draws itself among the stars |
| Fishing | he reels in and catches a fish |
| Marshmallow | it catches fire and he blows it out |
| Guitar | fish start jumping out of the water |
| Reading | the story floats out of the book |
| Laptop | he types fast until it finally works |
| Napping | he wakes with a start, then nods off again |

Other things to click: the **cabin door** (next pose), the **cat**, the **rider** on the far shore (he waves back), the lake and the sky.

Some things happen by themselves: the cat finds its own place for each pose, he yawns now and then, a firefly lands on his beanie, and between midnight and six he mostly sleeps.

## Install

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Open Lively Wallpaper, choose **Add wallpaper**, and pick `index.html`.

To try it without Lively, open `index.html` in a browser.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole wallpaper: the page, the drawings and the code |
| `LivelyInfo.json` | The name and description Lively shows |
| `thumbnail.png` | The preview picture in Lively's library |
| `docs/poses.png` | The picture at the top of this page |

Everything is drawn by code. The scene is 480 x 270 pixels, and the camera shows a 352 x 198 part of it. It uses no libraries and makes no network requests.
