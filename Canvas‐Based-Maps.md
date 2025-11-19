Setting the MiniMap Image Mode setting to `canvas` allows you to use the [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) to draw custom images for the minimap.

> [!IMPORTANT]
> When drawing to this canvas, you *must* call `saveCanvas` afterwards, or the changes will not be saved and propagated to other users.
> This function will likely take a second or more to execute, which unfortunately makes this feature unsuitable for ad-hoc animations.

## Canvas Data Size
The canvas map mode uses raw pixel data, which can get large quickly.  Each pixel is 4 bytes large, so a 512x512 canvas would be ~1MB, and a 1024x1024 canvas would be a little over 4MB in size.

When the `saveCanvas` function is called, this data is stored in Foundry's database and sent to every other connected user.  Using overly large canvas sizes can cause network issues.



## Cross-Origin Security and Tainted Canvases
The canvas allows you to draw images loaded from an `img` tag, but when using images hosted on domains *other* than where your Foundry instance is running comes with some additional caveats: Cross-Origin Resource Sharing (CORS)

Unless the image's host provides the HTTP headers for it (they usually don't), you will need to take some extra steps if you want to use such an image, because the browser will prevent reading data from the canvas once a cross-origin image has been drawn to it.

Setting the `img` tag's `crossOrigin` property to `anonymous` will prevent the canvas being tainted when the image is drawn to it.

See also: [CORS-Enabled Images](https://developer.mozilla.org/en-US/docs/Web/HTML/How_to/CORS_enabled_image)

## Example
<img width="350" align="right" alt="image" src="https://github.com/user-attachments/assets/e01f1f46-94cf-4340-bbd6-054448d6ee2e" />

```javascript
// The actual MiniMap instance
const map = game.MicroMap.map;

map.width = 512;
map.height = 512;

const ctx = map.canvas.getContext("2d");

const gradient = ctx.createLinearGradient(0, 0, map.canvas.width, map.canvas.height);
gradient.addColorStop(0, "white");
gradient.addColorStop(1, "black");

ctx.fillStyle = gradient;
ctx.fillRect(0, 0, map.canvas.width, map.canvas.height);

// Make sure the changes are actually saved, and other clients are notified
await map.saveCanvas();
```
