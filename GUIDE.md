# The genjutsu guide

How to set up genjutsu, use it in a meeting, and remove it.
For the signs and the download, see the [main page](README.md).

## The first start

The five signs work at once. Try them, or press `1` to `5`.

The Crow veil and the Blink step also need a picture of the empty room:

1. Press `b` and step out of the picture until it is done.
2. Keep the camera still afterwards. If it moves, press `b` again.

After disappearing, both the crow sign and the blink sign bring you back.

## Record your own signs

Hands differ. If a sign is often missed, press `r`, then the number of the effect, and hold the sign while it records.

## All keys

| Key | What it does |
| --- | --- |
| `b` | takes the picture of the empty room |
| `r`, then a number | records your own version of that sign |
| `n` | records ordinary hand movements that should not start an effect |
| `+` and `-` | accept signs more easily, or more strictly |
| `h` | hides the text |
| `q` | quits |

The keys work while the genjutsu window is in front.
The text in that window is never shown to the meeting.

## Use it in a meeting

The app needs free tools from others to reach your meeting.
It connects to them by itself, and tells you in its window if one is missing.

| | Mac | Windows |
| --- | --- | --- |
| For the picture | [OBS](https://obsproject.com) | nothing, it is included |
| For the sound | [BlackHole 16ch](https://existential.audio/blackhole/) | [VB-CABLE](https://vb-audio.com/Cable/) |
| Camera to choose in the meeting | OBS Virtual Camera | genjutsu Camera |
| Microphone to choose in the meeting | BlackHole 16ch | CABLE Output |

**On a Mac, prepare OBS once:** open it, click Start Virtual Camera, and allow it in System Settings when asked.
Then stop the virtual camera and quit OBS.

Restart your computer after installing BlackHole or VB-CABLE.
Then open genjutsu before the meeting, and choose the camera and microphone from the table in your meeting app.

For the best result:

- Turn off the background blur and the noise suppression of the meeting app. They can remove effects and sounds.
- Wear headphones, so that your microphone does not pick up the sounds a second time.
- Keep genjutsu open for the whole meeting. Without it, the meeting hears nothing from that microphone.

## Your privacy

genjutsu works on your computer, and its own code sends nothing over the internet.
It never saves your video or your voice.
It keeps your recorded signs, which are positions of hands and eyes, a log of the last run, and speed measurements.
If you press `b`, it also keeps that one picture of the empty room.

These files are in `~/Library/Application Support/genjutsu` on a Mac, and in `%APPDATA%\genjutsu` on Windows.

## Remove it

- **Mac:** quit genjutsu and drag it from Applications to the Trash.
- **Windows:** open Settings > Apps, choose genjutsu and click Uninstall. This also removes the camera.

Your recordings stay in the folder above, so delete it if you want them gone.

## If something goes wrong

- **Effects stutter or get slow:** the effects need a fairly fast computer, and they slow down while other programs keep it busy or while it is hot.
  Before a meeting, close programs and browser tabs you do not need, and let a hot computer cool down.
  The text in the genjutsu window shows the current speed as `video ... fps`. Around 30 is best, and below 20 looks choppy.
- **The crow sign is missed:** turn your hands a little, so that the camera sees both.
- **Anything else:** [open an issue](https://github.com/leowei31/genjutsu-app/issues) and say which computer and meeting app you use. The file `log.txt` in the folder named above often shows the cause. Issues are public, so read it before you share it.

## What is inside

The licenses of everything in the app come with it, in the file `LICENSES.txt`.
The sounds of the crows, the domain and the shrine are made from public domain recordings.
