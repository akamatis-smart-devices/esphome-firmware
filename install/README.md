# Akamatis firmware installer

The Firmware Update page links here with a model ID, for example
`/install/?model=hps-v1-1`. The installer looks up that ID in
`FIRMWARE_MODELS`, displays the model and hardware package, and uses ESP Web
Tools to flash the firmware over USB. A missing or unknown ID shows an error.

## Add a model

1. Put `webtool-manifest.json` and the firmware files it references in the
   hardware package folder at the repository root.
2. Add an entry to `FIRMWARE_MODELS` in [index.html](index.html). Use a unique
   lowercase ID with hyphens, the display name, and the exact folder name.
   Follow this existing entry as a template.

   ```js
   "hps-v1-1": {
     label: "HPS v1.1",
     folder: "c3-supermini-ld2410"
   },
   ```

3. Link the model on the Firmware Update page to `/install/?model=<id>`.
   Open the link and verify the displayed name and hardware package before flashing.
