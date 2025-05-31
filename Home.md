# Basic Usage

<img align="right" src="https://github.com/user-attachments/assets/8faf6c76-8de2-45ca-8d89-75e48dac963e" width="400">
MicroMap aims to be fairly simple and straightforward (unlike some of my other modules, admittedly).  It does provide some customizability, however, available from the usual Game Settings window.
<br><br>
Many of these options should be self-explanatory, such as the dimensions and position settings.

## Image Mode

Easily the most pertinent setting is `MiniMap Image Mode`, which can be set to either `Image` or `Scene`.

`Image` allows you to specify a static image to use for the minimap.
<img width="400" src="https://github.com/user-attachments/assets/0db4aabe-8261-4363-8013-29bd91b97775">

`Scene` will let you select a scene to display in the minimap.
<img width="400" src="https://github.com/user-attachments/assets/6e1f1774-deec-4abf-84ca-c506fe5c86aa">

Scene rendering mode can display a scene other than the one that is currently active, but does come with some restrictions.  See [Scene Rendering](https://github.com/Unarekin/FoundryVTT-MicroMap/wiki/Scene-Rendering) for more detail.

## MiniMap Shape

There are a few options available for the shape of the minimap -- Rectangular, circular, diamond, and an image mask.  Each of these settings will mask the minimap image (but *not* the overlay), and are sized to fit the dimensions specified.  As such, "circular" is really more of an ellipse if the minimap is set to non-square dimensions.

See also: [Image Masking](https://github.com/Unarekin/FoundryVTT-MicroMap/wiki/Image-Masking)

## Overlay

The minimap can be configured to show an image on top of the map image itself.  This is generally useful for adding a border to the minimap.  See [Overlays](https://github.com/Unarekin/FoundryVTT-MicroMap/wiki/Overlays) for more detail.

## Padding

The padding setting is a number of pixels from the edge of the window the minimap will be placed.

# Interactions

The minimap can be panned and zoomed by clicking and dragging and mouse wheel, respectively.  There are also some convenience features implemented via context menu when right-clicking on the minimap itself.

![image](https://github.com/user-attachments/assets/7ae7ac37-b31d-489e-90b3-dd05e492094b)
