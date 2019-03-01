To get started building your own stereo 360 WebVR player, go to [Vimeo](https://vimeo.com/upload) and upload your 360 video. Next, remix our Glitch example:

<a href="https://glitch.com/edit/#!/remix/aframe-vimeo-component">
<img src="https://cdn.glitch.com/2bdfb3f8-05ef-4035-a06e-2043962a3a13%2Fremix-button.svg?1504724691606" alt="Glitch remix badge" aria-label="remix" width="124" />
</a>

> For more on that see [Getting Started](Getting-Started-🚀)

Next, generate your own Vimeo API token to access your videos. You can [generate the token here](https://vimeo-authy.herokuapp.com/auth/vimeo/webgl), and then copy and paste it into the *.env* file from the Glitch project file browser.

Open the `examples/webvr-stereo.html` and change `id` in line 4 to your Vimeo video id, it should something like:
```html
<a-entity vimeo="id: vimeo_video_id;
                   leftEye:#leftEye;
                   rightEye:#rightEye;">
    <a-entity id="rightEye"></a-entity>
    <a-entity id="leftEye"></a-entity>
</a-entity>
```

Your stereo 360 WebVR player is now good to go, launch the Glitch live preview.