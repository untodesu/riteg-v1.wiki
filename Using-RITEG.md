# `riteg -h` output
```
usage: riteg [-B] [-o <prefix>] [-L <count>] [-F <fps>] [-Q <qval>] [-s <W>x<H>] <pipeline> [path...]
flags:
  -B          : Set batch mode, treat prefix as a dirname
  -o <prefix> : Set output file prefix (directory in batch mode)
  -L <count>  : Specify maximum amount of frames to render
  -F <fps>    : Specify the fixed framerate
  -Q <qval>   : Specify export JPEG quality (0..100)
  -s <W>x<H>  : Set window size (makes it non-resizable)
  <pipeline>  : Set the JSON pipeline
  [path...]   : Load image/images
```

# Example: Dry-run pipeline output
```
riteg json/vhs.v2.json
```
![image](https://github.com/untodesu/riteg/assets/41549137/a04ae955-3e82-4862-872e-305dd0eb57f1)

# Example: fixed-size window
```
riteg -w 800x600 json/vhs.v2.json
```
![image](https://github.com/untodesu/riteg/assets/41549137/17f86468-60b1-4b7e-a981-5291e6aef30c)

# Example: single image input
```
riteg json/vhs.v2.json media/mugshot.jpeg
```
![image](https://github.com/untodesu/riteg/assets/41549137/9ccba433-8f21-46a7-a7c4-5629fa69d494)

# Example: single image export
* The `-Q` option specifies JPEG quality (form 0 to 100)  
```
riteg -o output.jpg -Q100 json/vhs.v2.json media/mughsot.jpeg
```
![image](https://github.com/untodesu/riteg/assets/41549137/083f522a-0bcf-46f4-8f91-5986372de3c9)

# Example: batch export
* The `-L` option specifies maximum amount of frames to save (it will be infinite when unspecified)
* The `-F` option specifies constant framerate (it will be varying and calculated using `glfwGetTime()`)
* The `-o` option now treats its argument as a directory instead of a single filename
```
mkdir -p dist
riteg -B -o dist -Q100 -L300 -F30 json/vhs.v2.json media/mugshot.jpeg
```
![image](https://github.com/untodesu/riteg/assets/41549137/6ab56dbc-0380-41e0-ac40-51abb4273896)

# Example: batch export of multiple frames
* RITEG will load new images every frame if they exist in the command line.
* _Without specifying `-L`, it will stop at the last image and keep exporting it indefinitely_
```
mkdir -p dist
riteg -B -o dist -Q100 -L15 json/vhs.v2.json $(ls -v media/*)
```
![image](https://github.com/untodesu/riteg/assets/41549137/0c3a4a5b-cace-4c37-ae28-511f802a14d1)

