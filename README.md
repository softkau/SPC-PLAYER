## spcplayer
### An [.SPC](www.zophar.net/music/spc.html) music player

#### Compilation
**Linux**

    make linux

**OS X**

    make osx

The linux version uses OSS for sound output. It was last tested to run on Ubuntu 9.10. spcplayer may not always be able to successfully open /dev/dsp. If that occurs, verify you have write permissions on /dev/dsp and try again.

Make sure you have zlib devel installed before attempting to build.

**Usage on both systems**
    
    ./spcplayer filename.spc



For SPC files that were captured on older/legacy emulator, (i.e. ZSNES) enable `--separate-echo-buffer` option:
```sh
./spcplayer --separate-echo-buffer 'filename.spc'
```
Due to inaccurate emulation, memory addresses for echo buffers were overlapped with sequence data, corrupting the memory space on accurate emulation, where echo buffer and sequence data share same address space.
