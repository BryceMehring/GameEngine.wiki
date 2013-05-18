### Resource file structure:

To load a font, specify texture as the resource type and also include the .fnt file along with the image in the same directory. If the .fnt file is found, the texture will be loaded as a font, else the image will be loaded as a texture.

In the example below, if `PathToImage/font.png.fnt` exists, then this resource will be loaded as a font.

```
texture UniqueStringID PathToImage/img.png 
texture UniqueStringID2 PathToImage/font.png
shader UniqueStringID3 PathToShader/VertexShader.vert PathToShader/FragmentShader.frag
```