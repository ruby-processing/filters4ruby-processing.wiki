### Getting Started
* Update to ruby-processing-2.6.11+ to get support for 'watching' glsl files
* Use an editor that supports 'glsl' syntax highlighting [eg vim](https://github.com/beyondmarc/glsl.vim) other editors available

### Example to experiment with
The included edge detection sketches are a good starting point eg edge_detect_capture.rb if you've got a webcam.
```bash
rp5 watch edge_detect_capture.rb
```
then if using vim
```bash
vim data/edge_detect.glsl
# edit the line '#define EDGE_FUNC edge' to '#define EDGE_FUNC trueColorEdge'
:w # on save sketch will close and reload and you can carry on editing
```