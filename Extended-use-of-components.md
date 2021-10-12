Here can you find all extended attrs of the components

## Options
This component should be always used!

Here is a preview
```jsx
<Options
  title="Jimmy"
  description="Auf dieser Seite findest du ein paar Infos über mich, sowie meinen Musik Geschmack!"
  keywords="dergoogler,DERGOOGLER,DerGoogler,der_googler,Der_Googler,DER_GOOGLER,JIMMY,jimmy,dergoogler.com,www.dergoogler.com"
  canonical="https://derggogler.com"
  cardView="no"
  rainType="snowflakes"
  rainTypeChar="🎃"
  platform="ios"
/>
```

- `title` to set the page title
  - not all browser support this option
  - is will displayed as `About | Der_Googler`. You can edit this in the [config.js](https://github.com/DerGoogler/dgm-cms/blob/b4fa08d9edd8e4fbe6f8ac065dabf373bfa9b2f0/src/config.js#L5)
- `platform` to set the platform design (default is `android`)
  - `ios` will not work
- `cardView` to disable the card background (default is `yes`)
- `rainType` to display a effect on the site (selectable: `snowflakes` or `fireworks`)
- `description` to set an custom description
- `canonical` to set an custom canonical
- `keywords` to set custom keywords
- `rainTypeChar` set a custom char for snowflakes (default is `*` (works only with snowflakes)) 

## Cooldown

Here is a preview
```jsx
<Cooldown date="Jan 5, 2022 15:37:25"/>
```

- `date` default and is needed
- `expiredText` default and not needed (Useable for events with custom expired text)
- `days`, `hours`, `minutes` & `seconds` the usage to translate this in your own language

## Video

Here is a preview
```jsx
<Video src="/pages/videos/491746339253_status_6b3881efba404332958413c12a053dc5.mp4">
{/*for youtube videos*/}
<Video src="https://www.youtube.com/watch?v=vF3rjUoerjQ" type="video/youtube"/>
```

- `src` default and is needed
- `type` to set a custom video type (defalut is `video/mp4`)
- `controls` enable/disable video controls (default is `true`)
- `noSupportText` to set an custom not supported text (default is `Your browser does not support HTML video.`)

## Audio

Here is a preview
```jsx
<Audio src="audio.mp3">
```

- `src` default and is needed
- `type` to set a custom video type (defalut is `video/mpeg`)
- `controls` enable/disable video controls (default is `true`)
- `noSupportText` to set an custom not supported text (default is `Your browser does not support audios.`)

## Alert

Here is a preview
```jsx
<Alert title="Hello World!" message="This is an example" cancelable="true">Open</Alert>
```

- `title` to set a dialog title
- `message` to set a dialog message
- `cancelable` to make the dialog cancelable or not