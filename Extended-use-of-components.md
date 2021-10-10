# Extended use of components
Here can you find all extended attrs of the components

## Options
This component should be always used!
- `title="About"` to set the page title
  - not all browser support this option
  - is will displayed as `About | Der_Googler`. You can edit this in the [config.js](https://github.com/DerGoogler/dgm-cms/blob/b4fa08d9edd8e4fbe6f8ac065dabf373bfa9b2f0/src/config.js#L5)
- `platform="android"` to set the platform design (default is `android`)
  - `ios` will not work
- `cardView="no"` to disable the card background (default is `yes`)
- `rainType="fireworks"` to display a effect on the site (selectable: `snowflakes` or `fireworks`)
- `description="The description"` to set an custom description
- `canonical="https://dergoogler.com"` to set an custom canonical
- `keywords="hello,world,cool"` to set custom keywords

## Cooldown
- `date=""` default and is needed
- `expiredText="EXPIRED"` default and not needed (Useable for events with custom expired text)
- `days="d"`, `hours="h"`, `minutes="m"` & `seconds="s"` the usage to translate this in your own language

## Video
- `src="/pages/videos/google.mp4"` default and is needed
- `type="video/mp4"` to set a custom video type (defalut is `video/mp4`)
- `controls="true"` enable/disable video controls (default is `true`)
- `noSupportText="Your browser don't support videos"` to set an custom not supported text (default is `Your browser does not support HTML video.`)

## Audio
- `src="/pages/audios/google.mp3"` default and is needed
- `type="video/mpeg"` to set a custom video type (defalut is `video/mpeg`)
- `controls="true"` enable/disable video controls (default is `true`)
- `noSupportText="Your browser don't support audios"` to set an custom not supported text (default is `Your browser does not support audios.`)
