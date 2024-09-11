# Backglass

## I want to display the backglass at the appropriate aspect ratio

Add configuration to override the b2s size in the ini:
```
[Standalone]
B2SBackglassX = 5400
B2SBackglassWidth = 1201
```

Open the b2s in an editing tool (e.g. [B2SBackglassDesigner](https://github.com/vpinball/b2s-designer)) to determine the correct sizes. Center the image using a `1920` width.

## Part of my backglass is missing

Try turning on the b2s grill by adding the following to the ini:
```
[Standalone]
B2SHideGrill = 0
```