###Uniforms have been renamed
```glsl
uniform sampler2D texture; // iChannel0 in Shadertoy
uniform vec2 sketchSize; // iResolution in Shadertoy
```
###Main is changed
```glsl
void mainImage( out vec4 fragColor, in vec2 fragCoord )
// becomes
void main( void )
```
###Other renaming
```glsl
// fragCoord and fragColor had to be renamed into
gl_FragCoord 
gl_FragColor
```
###Y axis adjustment not required 

processing coordinates are inverted comment out or remove adjustment as in example glsl fragment
```glsl
vec2 uv = coords / sketchSize.xy;
  // processing is already using inverted y coordinates
  //	uv.y = 1.0-uv.y; 
```