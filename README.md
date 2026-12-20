# Lantern Lake

An animated pixel-art wallpaper for [Lively Wallpaper](https://www.rocksdanister.com/lively/) on Windows: a cabin on a quiet lake, a small character in a grey beanie, and his cat. The light follows your computer's clock, the weather changes, and visitors come and go.

![The lake at dawn, by day, at sunset and at night](docs/light.png)

![The lake in spring, summer, autumn and winter](docs/seasons.png)

## Through the day

| Time | What it looks like | What he tends to do |
| --- | --- | --- |
| Dawn, around 6 to 8 | Peach sky, mist on the lake, the last stars | Painting, coffee, the cat, fishing |
| Day, around 8 to 16 | Blue sky, clouds, pale planets, butterflies | Fishing, rowing, reading, coding, cloud watching, painting, a nap |
| Sunset, around 16 to 18 | Orange and purple, golden water | Painting, rowing, guitar, marshmallows, the first stars |
| Night, 18 to 6 | Stars, fireflies, lit windows | Everything, until he falls asleep after midnight |

The house goes dark around one in the morning. The moon has its real shape for tonight, worked out from the date.

**Click the moon** to swap day and night, with a quick sunset or sunrise in between. Click it again to swap back. Otherwise the lake goes back to following the clock once the real time catches up.

## Through the year

| Season | What changes |
| --- | --- |
| Spring, March to May | Pink blossom on the old tree, flowers in the grass, petals on the water |
| Summer, June to August | Deep green, and he wears a T-shirt |
| Autumn, September to November | Orange leaves that fall and float away on the lake |
| Winter, December to February | Bare branches, snow, and a scarf |

Each season takes over a few pixels at a time during its first three weeks. The months are those of the northern half of the world; you can also choose a season yourself.

![Fireworks, a thunderstorm, a rainbow and a night out in the boat](docs/sky.png)

## What happens on the dock

![The character's thirteen poses](docs/poses.png)

He changes pose every two and a half minutes, and walks, sits down and puts things away in between. Click him for a reaction:

| Pose | Click him and... |
| --- | --- |
| Standing | he skips a pebble across the lake |
| Warm drink | he takes a sip |
| Cat on his lap | he makes a fuss of it |
| Stargazing | a very bright shooting star crosses the whole sky. By day: a flock of birds, then a cloud that turns into something |
| Telescope | a constellation draws itself among the stars. By day: a hot-air balloon |
| Painting | he finishes the picture and starts another. He paints the sky and the lake as they look at that moment |
| Fishing | he reels in and catches a fish. Sometimes the cat steals it |
| Rowing boat | glowing fish swim rings around the boat |
| Marshmallow | it catches fire and he blows it out |
| Guitar | fish start jumping out of the water |
| Reading | the story floats out of the book |
| Laptop | he types fast until it finally works |
| Napping | he wakes with a start, then nods off again |

Other things to click: the **moon** (day or night), the **cabin door** (next pose), the **lantern** (study timer), the **cat**, the **boat** (he takes it out), the **tree**, the **rider** on the far shore, the animals, the lake and the sky.

**The cat** follows your mouse with its eyes, and pounces if you wiggle the mouse close to it. Left alone, it hunts fireflies and butterflies, bats at the fishing line and leaves paw prints in the snow.

Some things happen by themselves: the cat finds its own place for each pose, he yawns now and then, a firefly lands on his beanie, and between midnight and six he mostly sleeps.

## What comes and goes

- **Weather:** rain, thunderstorms, fog and (from November to March) snow that settles on the roof, the trees and his beanie. In the rain he opens an umbrella and the cat waits on the porch. Rain by day often ends with a rainbow. It is random: nothing is looked up online. Lightning is one soft glow that fades, never a flicker.
- **Meteor showers:** on the nights of the real ones, such as the Perseids in August and the Geminids in December, many more shooting stars cross the sky.
- **New Year:** fireworks over the mountains at midnight on 31 December, for a quarter of an hour. Click the sky to launch one yourself.
- **Northern lights:** on about one night in six.
- **Animals:** an owl on the roof at night, ducks crossing the lake by day, and deer drinking on the far shore, mostly at dawn and sunset.
- **The rider:** Rowan, who keeps the lanterns around the lake, in a green hooded cloak, and his white pony Moth. Rest the mouse on him and he plays the flute. Click him and he waves while his lantern flares up. When the fire is lit in the evening, he sometimes comes round and sits down with him. Click the rider while the fire is lit to invite him, and click the door to say goodbye.
- **Someone at home:** a shadow passes behind the windows now and then.
- **Special days:** string lights in December, a pumpkin at the end of October, and a cake on your birthday.
- **Music:** when something is playing, he picks up his guitar, the cat's tail keeps time and the fireflies pulse. Lively passes the page a set of loudness numbers; no sound is recorded, stored or sent.

## Study timer

Click the lantern. It burns blue, he works on his laptop for 25 minutes, and the minutes left are shown above it. Then he stretches, and it burns green for a 5-minute break. Click it again to stop.

## Settings

In Lively, open the wallpaper's **Customise** panel to choose the time of day, the weather, the season, the moon, his clothes, how often he changes pose, whether he sleeps at night, the timer's lengths, your birthday and more. The settings stay on your computer.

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
