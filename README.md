# SkySentinel

*By Avi Lochab*

**A system that finds military aircraft in satellite photos and identifies the type of each one, tested on benchmark photos it never saw in training.**

![SkySentinel's app analysing a satellite photo of an airfield: each aircraft boxed and named](assets/app_full_scene.jpg)

*The app at work on a test photo. Green: identified. Orange: flagged for a second look.*

## Highlights

- **Locates aircraft in full satellite photos and identifies each from 20 military types**, scoring 80.3 mAP
  on test photos it never saw in training, in line with the methods tested in the original MAR20 research paper.
- **Analyses a full photo in about 150 ms.**
- **Identifies aircraft type in close-up images with 77.2% accuracy** on test photos it never trained on, up
  from 65.7%, and 32 points above a simpler CNN baseline.
- **Keeps over 80% of its accuracy** under 45% cloud cover, heavy haze, 4x lower resolution or images darkened
  to a quarter of normal brightness.
- **A version with an added "no aircraft" answer correctly recognises 99.9% of close-ups of empty ground**,
  with no loss of accuracy on aircraft.

mAP is a standard score for how well a system finds and correctly labels objects. It rewards finding every
aircraft, placing a box tightly around it and naming the right type, and it penalises false finds. 100 is perfect.

## How it grew

SkySentinel began as a classifier. Given a close-up image of one aircraft, it named the type.

It grew into a system that scans a full satellite photo of an airfield, finds every aircraft in it, marks
where each one sits and names its type. Alongside it sits a separate close-up classifier, which names the
type of a single aircraft and also recognises when a close-up shows only empty ground.

## Tested the hard way

Every result here comes from the test photos of the MAR20 benchmark, which the system never saw while
learning.

An audit of the benchmark found that 39% of its test photos show ground that also appears in its training
photos. On the remaining 1,523, where no shared ground was found, the detector still scores 74.6 mAP, and the
close-up classifier 70.8%, still 31 points above a simpler CNN baseline.

Results are checked across repeated training runs. Retraining the close-up classifier from scratch
reproduces it exactly, bit for bit.

## Built for real conditions

Satellite photos are rarely perfect. Anyone who works with satellite imagery deals with haze, broken cloud,
low light and coarse resolution every day. To measure how SkySentinel copes, the test photos were damaged
on purpose, at five strengths each, and the detector was run again. It never saw a damaged photo while
learning.

It keeps over 80% of its undamaged score:

- with 45% of the photo under cloud
- in heavy haze
- with the photo darkened to 25% of its normal brightness
- at 4 times lower resolution

![How much of its detection score SkySentinel keeps under haze, cloud, darkness and lower resolution](assets/robustness.png)

## The app

SkySentinel runs as a simple app on a laptop. It has two views:

- **Full photo.** Upload a satellite photo of an airfield. The app marks every aircraft it finds, names each
  one's type and shows how sure it is. Answers it is less sure of are flagged for a second look.
- **Close-up.** Upload a close-up of one aircraft. The app gives the three most likely types, or says that
  there is no aircraft in the image.

## What's next

Next, SkySentinel will compare photos of the same airbase taken on different dates and report which
aircraft have arrived and which have left.

## Code

The source code is private. A walkthrough of the design and code is available on request.

Email: [lochabav@msu.edu](mailto:lochabav@msu.edu)

LinkedIn: [linkedin.com/in/avi-lochab-20207721b](https://linkedin.com/in/avi-lochab-20207721b)

## Credits

SkySentinel is trained and tested on the **MAR20** dataset. As its authors request, please cite:

> Wenqi Yu, Gong Cheng, Meijun Wang, Yanqing Yao, Xingxing Xie, Xiwen Yao, Junwei Han.
> MAR20: A Benchmark for Military Aircraft Recognition in Remote Sensing Images.
> Journal of Remote Sensing (Chinese), 2022.

Dataset: [gcheng-nwpu.github.io](https://gcheng-nwpu.github.io/), licensed CC BY-NC 4.0. The satellite photo in
the screenshot is from MAR20, shared under the same licence; the boxes and labels were added by SkySentinel.
