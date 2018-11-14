### Picture in Picture
``` javascript
button.addEventListener('click', async(event) => {
   if (video !== document.pictureInPictureElement)
       await video.requestPictureInPicture();
   else 
       await document.exitPictureInPicture()
})

```

#### Listeners
```javascript
let pipWindow

video.addEventListener('enterpictureinpicture', (event) => {
	// Video entered Picture-in-Picture
	pipWindow = event.pictureInPictureWindow
	console.log('Window size is ${pipWindow.width}x${pipWindow.height}')
	pipWindow.addEventListener('resize', onPipWindowResize)
})

video.addEventListener('leavepictureinpicture', (event) => {
	// Video left Picture-in-Picture
	pipWindow.removeEventListener('resize', onPipWindowResize)
})

function onPipWindowResize(event) {
	console.log('Window size changed to ${pipWindow.width}x${pipWindow.height}')
}
```