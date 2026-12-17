# Decoding audio

How dr14meter turns an audio file into samples. The code: `audio_file_reader.py`.

## How it works

- **`.wav` files are read directly**, at their own sample rate and bit depth. dr14meter's own
  header parser accepts integer PCM with a plain header (format tag 1) or a
  `WAVE_FORMAT_EXTENSIBLE` one whose sub-format is PCM, at 8, 16, 24 or 32 bit. It skips other
  chunks (`LIST`, `fact`, `bext`, `JUNK`, ...), and refuses floating-point, ADPCM, A-law, mu-law
  and RF64 files with a message. For a track of a cue image only that track's frames are read.
- **Every other format goes through ffmpeg**, which writes 16-bit PCM at 44.1 kHz as WAV to a
  pipe:

  ```
  ffmpeg -nostdin -v error [-ss START -to END] -i FILE -map_metadata -1 \
         -c:a pcm_s16le -ar 44100 -fflags +bitexact -f wav pipe:1
  ```

  On a pipe ffmpeg can't seek back, so it writes `0xFFFFFFFF` as the RIFF and `data` sizes; the
  length comes from the bytes received. `+bitexact` and `-map_metadata -1` keep the encoder name
  and tags out of the header. If ffmpeg fails, that file fails with ffmpeg's last error line,
  and the scan goes on.
- Resampling every non-WAV file to 44.1 kHz/16-bit is a known issue (`ROADMAP.md`). It is kept
  for now, because changing it changes results.
- Samples are divided by 2^(bits−1)+1. 8-bit WAV is still read as signed, a known issue.

## Why not the `wave` module

ffmpeg writes a `WAVE_FORMAT_EXTENSIBLE` header (format tag `0xFFFE`) for anything but mono or
stereo 16-bit: 5.1, quad, 24- and 32-bit. Many audio editors do the same. Python's `wave` module
reads that header only from Python 3.12; on 3.9–3.11 it fails with "unknown format: 65534".
No ffmpeg option was found that writes a plain header for 5.1. `wave` doesn't read floating-point files
on any version.

## Alternatives considered

- `scipy.io.wavfile` or `soundfile`: both read extensible headers, but scipy is a large optional
  dependency today and soundfile a binary one, and ffmpeg would still be needed for most formats.
- Raw PCM from ffmpeg with the channel count from ffprobe: no header to parse, but two processes,
  and a silently wrong result if ffprobe describes another stream than the one ffmpeg decodes.
- Requiring Python 3.12: no code, but it would drop 3.9–3.11 for one bug the parser fixes anyway.
