# FrameFit

**[Download FrameFit.zip](https://github.com/Builtfortuesday/FrameFit/releases/download/v1.0.0/FrameFit.zip)** · [Watch the Raspberry Pi 5 tutorial](https://youtu.be/LV0vl-oOEyU)

Turn a TV or spare monitor into a local photo frame. Backdrop keeps your entire picture in focus and fills empty space with a blurred copy. Try Fit and Fill on the same photo to compare.

## Quick start

1. Download **FrameFit.zip** above. The automatic GitHub source archives don't include the app.
2. Extract the whole ZIP into Downloads on your Raspberry Pi. Use Raspberry Pi OS with a desktop, Python 3.9 or later and a current browser.
3. Open Terminal in the folder containing `frame.py` and run `python3 frame.py`. Leave Terminal open while the slideshow plays.
4. Press **F** for full screen, **Space** to pause or **M** to switch display modes. Move the mouse or tap a picture to see the controls.
5. Replace the three sample images in `photos` with JPEG, PNG or WebP pictures, then reload the browser. Press **Ctrl+C** in Terminal to stop the server.

See `framefit/START_HERE.md` inside the ZIP for the full walkthrough. Tested in Chromium on Linux. Physical Pi 5 hardware has not been tested.
