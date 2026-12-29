# Distance replay for TinyNav PR 333

[Download the replay archive](./tinynav-distance-noise-e1f708b.zip?raw=1) to verify the 516 matched simulator scenarios for [e1f708b](https://github.com/UniflexAI/tinynav/pull/333/changes/e1f708b0e556fa944e5c5f627c2376373ee5f99c). This branch stores the measurements separately from the proposed code.

Archive SHA-256 is `bbd3c4fd5bb721d8988438566bb894c3e8291ccc4a88fef44166bfad0c2eea4d`.

After extraction, change to the directory containing `verify.py` and run the following with Python 3.9 or newer. The first command checks the manifest and reconstructs the distance tables. The second reconstructs the trim variation tables. Neither requires ROS or a network connection.

```sh
python3 -IB verify.py --write distance
python3 -B variation.py --write trim
```

Each entry is the median of trial mean absolute distance errors in millimetres. The last three columns compare the new version with the first PR revision, one matched scenario at a time. Lower is better. Ties are within 0.000001 mm.

| Position input | Cases | Upstream | Initial PR | Recheck | Better | Tie | Worse |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Clean | 12 | 248.936 | 14.899 | 14.899 | 0 | 12 | 0 |
| Independent 2 mm | 48 | 248.936 | 18.245 | 15.856 | 2 | 46 | 0 |
| Independent 5 mm | 72 | 248.936 | 22.162 | 18.279 | 35 | 30 | 7 |
| Independent 10 mm | 144 | 248.936 | 47.032 | 24.021 | 113 | 10 | 21 |
| Independent 20 mm | 144 | 248.936 | 127.116 | 64.300 | 129 | 0 | 15 |
| Correlated 10 mm | 72 | 248.936 | 23.133 | 21.992 | 28 | 38 | 6 |
| Drift -5 mm/s | 12 | 248.936 | 26.408 | 26.408 | 0 | 12 | 0 |
| Drift +5 mm/s | 12 | 248.936 | 19.807 | 19.807 | 0 | 12 | 0 |

Read the per-gain rows in `summary.csv` before extrapolating these numbers. Two of the three calibrations deliberately introduce drive bias, which also drives up the pooled upstream median. At 20 mm independent noise and **nominal calibration**, the medians are 21.84 mm upstream, 35.71 mm initial PR and 23.60 mm with recheck. Recheck beats upstream in 26 of those 48 cases and loses in 22. With 0.85 or 1.15 drive gain it beats upstream in all 96 corresponding cases.

The largest increase from the initial PR is case 176 (gain 1.15, speed drop, 10 mm, seed 31004). Its error rises from 21.96 to 78.89 mm. Another cost is more variation in the correction. Summing the absolute successive differences of command minus request over 8 s gives medians of 2.140 and 2.267 m/s at 10 mm, and 2.789 and 3.057 m/s at 20 mm. This diagnostic measures changes in trim. It cannot establish mechanical smoothness or hardware performance.
