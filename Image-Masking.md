Image masking involves using an image to determine which parts of the minimap insert should be visible.  It is often useful to pair an image mask with an overlay border to ensure the map image does not show outside of the border.

When using an image mask, you can use a grayscale image to specify the opacity of a given pixel of the minimap -- with black being wholly transparent and white being wholly opaque.

### Sizing

Image masks are sized in the same way as an [Overlay](https://github.com/Unarekin/FoundryVTT-MicroMap/wiki/Overlays) image, and use the same size settings to do so.

### Creating an Image Mask

When creating a custom mask for an overlay image, I've found it effective to use an image editor that supports layers and use the overlay image as a guide when actually drawing the mask.  Having some overlap in visible area with the actual overlay image is not a problem, and can help avoid issues with transparency on the edges of the overlay image.

| ![image](https://github.com/user-attachments/assets/be7500ea-9c39-462d-8761-1bd04428dd55) | ![image](https://github.com/user-attachments/assets/3bcc0b8d-6e6a-4eef-ac7f-5f88d887cf88) | ![image](https://github.com/user-attachments/assets/6ed37da7-2e5d-48e7-bf30-f68e7a67ede4) |
|:--:|:--:|:--:|
| Overlay image | Mask | Layered |
