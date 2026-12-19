# Lantern Lake

An animated pixel-art wallpaper for [Lively Wallpaper](https://www.rocksdanister.com/lively/) on Windows: a cabin on a quiet lake, a small character in a grey beanie, and his cat. The light follows your computer's clock, the weather changes, and visitors come and go.

![The lake at dawn, by day, at sunset and at night](docs/light.png)

## Through the day

| Time | What it looks like | What he tends to do |
| --- | --- | --- |
| Dawn, around 6 to 8 | Peach sky, mist on the lake, the last stars | Coffee, the cat, fishing |
| Day, around 8 to 16 | Blue sky, clouds, pale planets, butterflies | Fishing, reading, coding, cloud watching, a nap |
| Sunset, around 16 to 18 | Orange and purple, golden water | Guitar, marshmallows, the first stars |
| Night, 18 to 6 | Stars, fireflies, lit windows | Everything, until he falls asleep after midnight |

The house goes dark around one in the morning.

**Click the moon** to swap day and night, with a quick sunset or sunrise in between. Click it again to swap back. Otherwise the lake goes back to following the clock once the real time catches up.

## What happens on the dock

![The character's eleven poses](docs/poses.png)

He changes pose every two and a half minutes, and walks, sits down and puts things away in between. Click him for a reaction:

| Pose | Click him and... |
| --- | --- |
| Standing | he skips a pebble across the lake |
| Warm drink | he takes a sip |
| Cat on his lap | he makes a fuss of it |
| Stargazing | a very bright shooting star crosses the whole sky. By day: a flock of birds, then a cloud that turns into something |
| Telescope | a constellation draws itself among the stars. By day: a hot-air balloon |
| Fishing | he reels in and catches a fish |
| Marshmallow | it catches fire and he blows it out |
| Guitar | fish start jumping out of the water |
| Reading | the story floats out of the book |
| Laptop | he types fast until it finally works |
| Napping | he wakes with a start, then nods off again |

Other things to click: the **moon** (day or night), the **cabin door** (next pose), the **lantern** (study timer), the **cat**, the **rider** on the far shore, the animals, the lake and the sky.

Some things happen by themselves: the cat finds its own place for each pose, he yawns now and then, a firefly lands on his beanie, and between midnight and six he mostly sleeps.

## What comes and goes

- **Weather:** rain, fog and (from November to March) snow that settles on the roof, the trees and his beanie. In the rain he opens an umbrella and the cat waits on the porch. It is random: nothing is looked up online.
- **Northern lights:** on about one night in six.
- **Animals:** an owl on the roof at night, ducks crossing the lake by day, and deer drinking on the far shore, mostly at dawn and sunset.
- **The rider's visit:** when the fire is lit in the evening, the rider sometimes comes round and sits down with him. Click the rider while the fire is lit to invite him, and click the door to say goodbye.
- **Someone at home:** a shadow passes behind the windows now and then.
- **Special days:** string lights in December, a pumpkin at the end of October, and a cake on your birthday.
- **Music:** when something is playing, he picks up his guitar, the cat's tail keeps time and the fireflies pulse. Lively passes the page a set of loudness numbers; no sound is recorded, stored or sent.

## Study timer

Click the lantern. It burns blue, he works on his laptop for 25 minutes, and the minutes left are shown above it. Then he stretches, and it burns green for a 5-minute break. Click it again to stop.

## Settings

In Lively, open the wallpaper's **Customise** panel to choose the time of day, the weather, how often he changes pose, whether he sleeps at night, the timer's lengths, your birthday and more. The settings stay on your computer.

## Install

1. Download this repository (**Code > Download ZIP**) and unzip it.
2. Open Lively Wallpaper, choose **Add wallpaper**, and pick `index.html`. Keep the files together, so that Lively finds the settings.

To try it without Lively, open `index.html` in a browser.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole wallpaper: the page, the drawings and the code |
| `LivelyInfo.json` | The name and description Lively shows, and the switch that lets the page hear how loud the music is |
| `LivelyProperties.json` | The settings in Lively's **Customise** panel |
| `thumbnail.png` | The preview picture in Lively's library |
| `docs/` | The pictures on this page |

Everything is drawn by code. The scene is 480 x 270 pixels, and the camera shows a 352 x 198 part of it. It uses no libraries and makes no network requests.
