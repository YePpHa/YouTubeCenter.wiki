YouTube now provides audio formats, but they are using an uncommon codec. The custom filename is not supported for the audio format as therefore it will only download the audio file as "videoplayback" (YouTube Center is not able to at the moment to change this).

The audio file has the mime-type: "audio/mp4" and therefore should have the file extension: "m4a" or "mp4". You will therefore have to rename the files yourself after download.

The audio formats can have the following bitrates (quality of the audio): 49 Kbps, 128 Kbps and 256 Kbps.

The uncommon codec is Dash and some media players can't play this. For example VLC Player and Windows Media Player (probably needs the correct codec) can't play them. The audio codec is AAC and should be playable by most audio libraries.

If you want to be able to play these audio files. The media player should be able to understand the Dash codec, which MPC should be able to.

The media info of an 128 Kbps audio file:
```
General
Format                                   : dash
Codec ID                                 : dash
File size                                : 2.18 MiB
Duration                                 : 2mn 24s
Overall bit rate mode                    : Constant
Overall bit rate                         : 127 Kbps

Audio
ID                                       : 1
Format                                   : AAC
Format/Info                              : Advanced Audio Codec
Format profile                           : LC
Codec ID                                 : 40
Duration                                 : 2mn 24s
Bit rate mode                            : Constant
Bit rate                                 : 126 Kbps
Channel(s)                               : 2 channels
Channel positions                        : Front: L R
Sampling rate                            : 44.1 KHz
Compression mode                         : Lossy
Stream size                              : 2.16 MiB (99%)
```