# Blood Pressure

It squeezes videos. Blood Pressure is an H.264 video encoder written from scratch in the [Blood](https://github.com/anomalyco/blood) language. Give it a finished video and it writes a smaller MP4 that websites and browsers play, with its index first so playback starts right away.

    blood-pressure film.mp4 small.mp4                  good quality, whatever size that takes
    blood-pressure --max-mb 7.4 film.mp4 small.mp4     fit under 7,400,000 bytes

![The same frame three times: the original at 46.7 MB, Blood Pressure at 7.4 MB, and x264 at about the same size](docs/comparison.jpg)

## What's in it

About 3,700 lines of Blood and no packages:

- **H.264 High profile:** I, P and B pictures, CABAC, 4x4 and 8x8 transforms, quarter-pixel motion, in-loop deblocking
- **Choosing where bytes go:** rate-distortion decisions with real CABAC costs, finer quality for blocks that later pictures copy, and more care for smooth areas such as skies
- **Fitting a size:** it encodes at a few qualities, then spends what is left on the scenes where it buys the most
- **MP4 reading and writing**, cut detection, and all cores used at once

`ffmpeg` does two jobs: it unpacks the input's pictures, and it packs the sound again when needed. No existing video encoder is used.

## Install

You need [Blood](https://github.com/anomalyco/blood) 0.0.22 or later, and `ffmpeg` on your PATH.

    git clone https://github.com/KevinZelman/blood-pressure
    cd blood-pressure
    blood test
    blood build -o blood-pressure

It has been run on 64-bit Linux, with Blood 0.0.22 and 0.0.28. It hasn't been tried on macOS or Windows.

## Options

| Option | What it does |
|---|---|
| `--quality N` | 10 to 48, where lower looks better. 29 if left out |
| `--max-mb N` | Fit under N million bytes instead |
| `--height ROWS` | Make the pictures smaller, such as 720 |
| `--half-rate` | Keep every second picture, so 60 a second becomes 30 |
| `--sound KBPS` | Pack the sound again at this rate |
| `--from-601` | Repair colours: BT.601 to BT.709. For videos made by piping RGB frames into ffmpeg with no colour options, whose reds play slightly orange |
| `--check FILE.yuv` | Also save the pictures the encoder expects a player to show |

AAC sound is copied untouched, unless it would take over a sixth of a small `--max-mb` file.

## How good is it?

Two cartoon films at 1080p, against x264 (`medium`, two passes). SSIM is closeness to the original, where 1 is identical.

| Film | Blood Pressure | x264 |
|---|---|---|
| 50 s at 60 fps | 6.5 MB, SSIM 0.964 | 7.0 MB, SSIM 0.961 |
| 2 min 5 s at 24 fps | 8.1 MB, SSIM 0.939 | 8.0 MB, SSIM 0.940 |

Sizes are for the pictures only. That is about level on these two films, and we haven't measured live action. x264 was three to five times faster.

For very small files, a newer format does better. On the second film, SVT-AV1 reached 0.979 in 9.2 MB with sound.

To check that the pictures are right, compare what the encoder expects with what `ffmpeg` decodes. The files should be identical:

    blood-pressure --check mine.yuv in.mp4 out.mp4
    ffmpeg -i out.mp4 -pix_fmt yuv420p -f rawvideo theirs.yuv
    cmp mine.yuv theirs.yuv

## Limits

- Input is MP4 or MOV. For other files, or fragmented MP4, try `ffmpeg -i IN.mkv -c copy OUT.mp4` first.
- Output is 8-bit 4:2:0. HDR video needs turning into SDR first.
- A changing frame rate is evened out.
- Pictures wait in memory, up to about 3 GB plus working room.

## Where the code is

| File | Job |
|---|---|
| `main.blood` | Options, cuts, fitting a size |
| `mp4.blood` | Reading and writing MP4 |
| `group.blood` | Order of pictures, headers |
| `tree.blood` | Which blocks deserve more bytes |
| `picture.blood` | Choosing how to code each block |
| `motion.blood`, `intra.blood`, `pixels.blood` | Finding and building predictions |
| `transform.blood`, `deblock.blood` | Transforms, rounding, smoothing block edges |
| `grid.blood`, `cabac.blood`, `bits.blood`, `tables.blood` | Writing the bits |

## Licence

MIT. The CABAC and deblocking number tables were read out of Cisco's OpenH264, under its own BSD licence: see [THIRD-PARTY.md](THIRD-PARTY.md). H.264 is covered by patents in some countries, which may matter if you use it commercially.

Made by [Kevin Zelman](https://github.com/KevinZelman) with Claude.
