The config files for the outputs are simple json files and are located in `/data` (or any other path if changed in `server/src/config.ts`)

To acess the output use (for example the config file is named `myOutput.json`) `http://localhost/out/myOutput`

In order to organise your outputs you can use folders.

They need to have the following syntax

````ts
{
    "els": [
        {
            "id": "a unique indetifier for each element",
            "type": "img" | "video" | "audio" | "color",
            "src": // self explaining // relative to `/assets` (or any other path if changed in `server/src/config.ts`)
            "position": { // not needed for audio // default {x: 0, y: 0, h: 100, w: 100}
                "x": number //0 is left, 100 is right
                "y": number //0 is top, 100 is bottom
                "h": number //100 is full height of viewport
                "w": number //100 is full width of viewport
            },
            "map": {
                "property": sACN channel (to use multiple universes: (for example Universe 2, channel 1): 513)
                // common properies:
                  "opacity", "x", "y", "h", "w", "r", "g", "b" ...: // self explaining
                  "xC", "xF", "yC", ...: // 16bit position (C = coarse channel, F = fine channel)
                  "playbackMode": //6-15: Paused, 16-25: Play, 26-35: Play from begin, 36-45: Loop, 46-55: Loop from begin
            },
            "options": {
                "muted": bool
                "volume": 0-1 //max volume
            }
        }
    ]
}
````