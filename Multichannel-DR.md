# Multichannel DR

How dr14meter measures files with more than two channels (5.1, quad, ...).

## The rule

- ffmpeg decodes every channel; nothing is downmixed.
- For each channel: the RMS of the loudest 20 % of the 3-second blocks, and the second-highest
  block peak. The channel's DR is `20·log10(peak / RMS)`, and never below 0.
- The track's DR is the mean of the channel values, rounded. Every channel counts the same, LFE
  included.
- A silent channel counts as DR 0 and is still part of the mean.

This is what the DR specification describes: "The overall DR is finally calculated as the
average of the channel DR values rounded to the next integer value." It was written with stereo
in mind and has no rule for LFE or empty channels. dr14meter keeps it as the default, so that
values stay comparable.

## Quiet channels

Every channel counts the same, so quiet channels skew the mean. A silent channel (an empty
surround channel in a 5.1 file) counts as DR 0 and pulls the mean down. A near-silent one can
have a very high DR, because its few peaks stand far above its RMS, and push the mean up.

## Weighting by loudness

`--weight_channels_by_loudness` (unofficial) weights each channel's DR by the channel's power in
its loudest blocks, the mean square that its DR is computed from:

    DR = Σ (power_c · DR_c) / Σ power_c

A channel 10 dB quieter than another counts a tenth as much, a silent one not at all. It applies
only to tracks with more than two channels; the reports then say "Weighted DR value" instead of
"Official DR value".

## Ideas

In `ROADMAP.md` ("Multichannel files"): per-channel DR and RMS in the extended report, and a
notice when a channel is silent or near-silent.

## Source

[Measuring DR, version 1.3 (2009), archived](https://web.archive.org/web/20131206121248/http://www.dynamicrange.de/sites/default/files/Measuring%20DR%20ENv3.pdf)
