⚠️⚠️⚠️ This is an initial draft. ⚠️⚠️⚠️ 

## Requirements

We need following information for Android App builder:

- a fully functioning APK:
  - proper package name and version
    - both are inspectable with `aapt2` tool, download instruction: https://developer.android.com/tools/aapt2#download_aapt2
      - `aapt2 dump badging myapp.apk`
  - preferably good icon and application label
  - it is advised to test app from https://app-live.browserstack.com (allows to check it is properly functioning and check icon and application label)
- title (30 chars max)
- description (80 chars max)
- square icon (at least 48x48 ; at least a bit bigger is good, but beware the icon must be readable / recognizable at this low res)

We also need presentation information:
- ideally, an HTML presentation page to be used on the hotspot (self-contained, with all its resources)
- or **at least** a presentation text, unlimited length and paragraphs (usually it is hard for the customer to provide, in which case we will reuse a "default" layout)

Sample package containing the presentation page and APK: https://drive.offspot.it/f-droid/org.ligi.survivalmanual_428.zip

Note that if you want to support multiple language, we will have to create one package per language so that the app is properly listed in all languages in the imager service and the hotspot. Consequence is that we need the title, description and presentation in all languages obviously.

## Configuration

If not already provided, build the package with presentation page and APK (see https://drive.offspot.it/f-droid/org.ligi.survivalmanual_428.zip as an example).

Then upload both the illustration and the ZIP package to drive.offspot.it

Finally, configure the package in the catalog: make a PR to modify https://github.com/offspot/offspot-config/blob/main/src/offspot_config/catalog.json

Sample good configuration:

```
    {
        "ident": "org.ligi.survivalmanual.offspot.kiwix.org",
        "domain": "org.ligi.survivalmanual",
        "kind": "files",
        "title": "Survival Manual",
        "description": "Downloadable Android APK. Learn how to survive",
        "languages": [
            "eng"
        ],
        "tags": [
            "android"
        ],
        "icon_url": "https://drive.offspot.it/f-droid/org.ligi.survivalmanual.png",
        "download_url": "https://drive.offspot.it/f-droid/org.ligi.survivalmanual_428.zip",
        "download_size": 5528415,
        "download_checksum": {
            "algo": "md5",
            "value": "620510a857da1655b931081c2f85e33a"
        },
        "via": "zip"
    }
```