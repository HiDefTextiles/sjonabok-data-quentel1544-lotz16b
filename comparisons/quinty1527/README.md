# Quinty 1527 and Quentel 1544 sample comparison

The existing Sjónabók C++ sub-motif matcher found three exact shape overlaps of 16, 23 and 92 filled cells. All three link Quinty archive page n24, candidate b1, to Quentel Lotz 16b archive page n98, candidate p1. The date orders these particular printings. Similarity alone does not establish which printing first used the design or which is better.

The inputs were the draft counted grids from [Quinty 1527 n24](https://archive.org/details/quinty1527livrebnfbtv1b105260462/page/n24/mode/1up) and [Quentel 1544 n98](https://archive.org/details/Quentel1544EinNewMET/page/n98/mode/1up). The [result](pairs.csv) uses the matcher defaults of 10 minimum filled cells, 0.80 minimum intersection-over-union and a shift of one cell. It allows rotation and reflection.

To reproduce, place the two Quinty n24 TXT files in one directory and the Quentel n98 TXT file in another. Run `sjonabok/cpp/submotif/bin/submotif EARLY_DIR LATE_DIR` with the executable built from the pinned Sjónabók submodule.
