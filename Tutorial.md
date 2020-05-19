# Help 

## External

Strongly suggested to look at the examples in this repository:

[Examples](https://github.com/shawnlawson/The_Force/tree/gh-pages/shaderExperiments)

Workshop files:

[The Force Workshop](https://github.com/shawnlawson/The_Force_Workshop)

_The Book of Shaders_, highly recommended, note that uniform names are slightly different:

[The Book of Shaders](https://github.com/patriciogonzalezvivo/thebookofshaders)

## Quick, Up and Running

Hello World

```glsl
main() {
     gl_FragColor = vec4(0,0,0,1);
}
```

Color

Debugging

### Coordinate Space
#### Cartesion

Pretty easy, the function uvN() returns the current pixel as a vec2 in normalized (0.0 - 1.0) space. Top-left is (0, 0) and bottom-right is (1, 1). Pixels are not square. They match the aspect ration of the viewport.

The function uv() returns the current pixel as a vec2 in typical four-quadrant cartesian space. Center is (0, 0) with positive values up and right, negative values left and down. Pixels are square. Top and bottom values are likely 1 to -1. Left to right depends on the size of your window, probably something like -1.3 to 1.3. 

Output like the following to see

```glsl
gl_FragColor = vec4(uvN().x, uvN().y, 0., 1.);
//or
gl_FragColor = vec4(uv().x, uv().y, 0., 1.);
```

#### Polar

To get something that resembles polar coordinates, I use the following

```glsl
float theta = atan(uv().x, uv().y);
float radius = length(uv());
```
Typically arc tangent is y over x, but I prefer the seam at the bottom. This gives a float value in PI2 of the angle from the bottom. Radius gives the distance from the center. If you want to see this then output like the following

```glsl
gl_FragColor = vec4(theta, 0., 0., 1.);
//or
gl_FragColor = vec4(radius, 0., 0., 1.);
```

#### Rotate, Translate, Scale

Uniforms


## Generators

Sound
* Mic, Line 
* File
* URL

## Texture Units

#### Web Camera

To access the web camera: 
- Click on the gradient button (texture panel) on the bottom bar. 
- Click the top left empty texture channel to select
- Click the web camera button (row 0, column 3), circle with dot image.
- Use code below to see

```GLSL
void main () {
    vec2 uvN = uvN();
    vec4 cam = texture2D( channel0, uvN);
    gl_FragColor = vec4(cam.rgb, 1.0);
}
```