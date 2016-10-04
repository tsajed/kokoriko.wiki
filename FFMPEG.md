FFMPEG is a cross platform solution to record, convert and stream audio and video. 

### How are we using FFMPEG?

We are interested in two things: 
 * Changing from stereo to mono.
 * Changing the sample rate.

```bash
input=example.wav
mono=1                          # only 1 channel needed for mono
rate=22400                      # given in Hertz
output=example.mono.22400.wav   
ffmpeg -i $input        \
       -channels $mono  \
       -rate $rate      \
       $output
```