# Measuring DR

How dr14meter computes a track's and an album's DR from the decoded samples. The code:
`compute_dr14.py`.

## The rule

- Each channel is cut into blocks of 3 seconds: 132,480 samples at 44.1 kHz, as the DR
  specification gives it, and exactly 3 s at other rates. For each block: its peak, and its RMS
  scaled by √2.
- A channel's DR is `20·log10(peak / RMS)`, with the second-highest block peak and the RMS of
  the loudest 20 % of the blocks. It is never below 0.
- The track's DR is the mean of its channels' DR (see [Multichannel DR](Multichannel-DR)),
  rounded to the nearest integer. Halves round up: 6.5 is DR7.
- The album's DR is the mean of the tracks' unrounded values, rounded once in the same way.

## Differences from the specification

- **Exact block values.** The DR specification collects the block values in a histogram of
  0.01 dB steps and takes the loudest 20 % from it. dr14meter sorts the exact values instead.
  The two ways can differ by a few thousandths of a dB, which changes the result only when a
  value lies that close to .5: then it can round to the other integer.
