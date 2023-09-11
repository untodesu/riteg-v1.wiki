# Usage
```
usage: riteg [-h] [-o <path>] [-s <w>:<h>] [-f <fps>] [-c <count>] <pipeline> [paths...]
options:
   -h          : print this message and exit
   -o <path>   : specify output path. {} is substituted to frame index.
   -s <w>:<h>  : specify window size (makes the window non-resizable).
   -f <fps>    : specify fixed framerate (frametime = 1 / FPS).
   -c <count>  : specify maximum amount of frames to export.
```

# Example: Dry-run pipeline output
```
riteg json/vhs.v2.json
```
![image](https://github.com/untodesu/riteg/assets/41549137/d85aa3d8-7a9c-4409-b249-cae305fc7130)

# Example: fixed-size window
```
riteg -s 800:600 json/vhs.v2.json
```
![image](https://github.com/untodesu/riteg/assets/41549137/e7f7c56f-e4ff-478f-a5c0-ab13ed5ca182)

# Example: single image input
```
riteg json/vhs.v2.json media/mugshot.jpeg
```
![image](https://github.com/untodesu/riteg/assets/41549137/48096313-ef29-485a-a4f0-a69fff97cd9b)

# Example: single image export
```
riteg -o output.jpg json/vhs.v2.json media/mughsot.jpeg
```
![image](https://github.com/untodesu/riteg/assets/41549137/3aa78151-bbb9-41e7-98af-ad526b0a8711)

# Example: batch export
* The `-c` option specifies maximum amount of frames to save.
* The `-f` option specifies constant framerate for each frame.
* The `{}` in the output path is substituted with `%llu` in sprintf terms
```
mkdir -p dist
riteg -o dist/{}.jpg -c300 -f30 json/vhs.v2.json media/mugshot.jpeg
```
![image](https://github.com/untodesu/riteg/assets/41549137/f5cb9c19-963d-4d68-81f6-5566cf63eab1)

# Example: batch export of multiple frames
* RITEG will load new images every frame if they exist in the command line.
* RITEG will stop at the last input frame and will export it until it reaches amount specified in `-c`
```
mkdir -p dist
riteg -o dist/{}.jpg -c20 -f30 json/vhs.v2.json `ls -v media/*`
```
![image](https://github.com/untodesu/riteg/assets/41549137/844eb6ef-4cf0-4fa2-b652-dbda3ce8c530)

# Frame number substitution
* The parser replaces every `%` entry with `%%` to prevent issues with sprintf.
* Every `{` character is replaced with a single `%`.
* Every `}` character is replaced with `llu`.
* This allows to specify padding and whatnot: `{05}` will turn into `%05llu`
* RITEG allows for only one substitution. Anything past it will not be substituted.

