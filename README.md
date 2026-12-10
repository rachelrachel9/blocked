# blocked

Turn any photo into chunky pixel blocks, right in your browser.

**[Try it live →](https://USERNAME.github.io/REPO/](https://rachelrachel9.github.io/blocked/)**

![Dragging the before/after divider and changing the pixel size](screenshots/demo.gif)

## What it does

- **Add a photo:** choose a file or drag one onto the page.
- **Pick the blockiness:** use the slider, or a preset (Fine, Chunky or Abstract).
- **Compare:** drag the divider to see the before and after side by side.
- **Download an image:** save a full-size PNG of the pixelated photo.
- **Download a GIF:** save an animation that goes from blocky to sharp.
- **Dark mode:** it follows your system setting, or you can switch it yourself. Your choice is remembered.

![The blocked home screen, with the example photo half pixelated](screenshots/screenshot.png)

## Private by design

Your photos never leave your device. Everything runs in your browser, and nothing is uploaded or stored.

## Why I built it

I like taking photos, and I'd pixelated a few of my own using different AI tools. It's fun to see a photo as chunky blocks, then watch it come back into focus. Once I'd done it a few times, I wanted a quick tool that made it easy to repeat. It was also a fun way to experiment with Claude Code and Design.

## Run it locally

There's no build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript)
- `example.jpg`: the sample photo on the home screen
- `screenshots/`: the images in this README

## Credits

GIF encoding uses [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers (MIT License).
