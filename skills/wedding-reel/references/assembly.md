# Joining the film

## In an editing app

1. Start a 9:16 project at 1080 × 1920. Put the scene clips in order and mute them.
2. Put the mist clip on a layer above each join at double speed, with the blend mode **Screen**. Screen keeps the mist see-through, so also cross-fade the two scenes for half a second under its thickest part.
3. Add the words as text layers, fading in one line at a time.
4. Add the music, and fade the sound out over the last second.
5. Export as MP4, 1080p, and watch it once on a phone with the sound on.

## On a computer with FFmpeg

Only when the user has asked you to make the film and you can run commands. Use FFmpeg if it is already there, and ask before installing anything. Keep the original clips.

1. **Same shape:** scale and crop each clip to 1080 × 1920 and set one frame rate.
2. **Scenes:** join with a half-second `xfade`, placed while the mist fully covers the frame.
3. **Mist over black:** use its brightness as its transparency.
   - Set a colour format such as `yuv444p` **before** `split`. Otherwise the grey copy can turn the whole mist grey.
   - Cut off the darkest values, for example `lut=y='clip((val-48)*2.6,0,255)'`, so the edges do not look dirty.
   - Enlarge the mist by about 20 percent so that no corner stays open.
4. **Words:** draw them as transparent 1080 × 1920 pictures in a browser, which shapes Indian scripts correctly, then fade each one in with `overlay`. FFmpeg's `drawtext` can break joined letters.
5. **Export:** H.264, `yuv420p`, AAC sound and `+faststart`, so that it plays in WhatsApp.
6. **Check:** make a contact sheet with one frame per second, then look closely at two frames per second around each join.
