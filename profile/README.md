# Conan 的数学笔记 · Conan's Math Notes

[在 YouTube 看视频 · Watch on YouTube](https://www.youtube.com/@conanmathnotes)　/　[转笔实验 · Pen Spin Lab](https://github.com/conanmathnotes/pen-spin-lab)　/　[English guide](https://github.com/conanmathnotes/pen-spin-lab/blob/main/README.en.md)

一个猜想对不对，有时只要改一个数，就能看出端倪。这里放着视频里用到的程序、数据和随机种子。你可以先猜一猜会发生什么，再亲手试一遍。

Sometimes changing a single number can put a conjecture to the test. Here you'll find the code, data and random seeds behind the videos. Make a prediction, then try it yourself.

## EP07　只差 20 毫秒，会怎样？
### What difference can 20 milliseconds make?

同一支笔，从同一个位置、同一个角度落下。机械手两次都从第七个手势开始。第二次，它提前了 20 毫秒换手势。

In this simulation, the same pen drops from the same position at the same angle. The hand starts in pose 7 both times. On the second run it switches to pose 8 just 20 ms earlier.

![同一落笔 845239，36 号格在 0.97 秒触地，37 号格通过一分钟测试。Same drop, seed 845239. Start 36 hit the floor at 0.97 s. Start 37 passed the 60 s test.](https://raw.githubusercontent.com/conanmathnotes/.github/main/profile/start.svg)

从 36 号格开始，笔在 0.97 秒时触地。从 37 号格开始，笔转满了一分钟。换一次落笔，还会是 37 号格更好吗？可以打开[完整数据表](https://github.com/conanmathnotes/pen-spin-lab/blob/main/evidence/phase48.csv)，对照 128 次落笔各自的 48 个起点。

The pen hit the floor at 0.97 s from start 36 and spun for a full minute from start 37. Would start 37 still do better on a different drop? The [full data](https://github.com/conanmathnotes/pen-spin-lab/blob/main/evidence/phase48.csv) cover all 48 starting ticks for each of 128 drops.

**查这两次记录 · Inspect these two runs**<br>
在有 Git 和 Python 3.12 的环境里运行。以下命令读取实验数据。<br>
With Git and Python 3.12 installed, run these commands to read the saved results.

```sh
git clone https://github.com/conanmathnotes/pen-spin-lab.git
cd pen-spin-lab
python -B -X utf8 replay_sample.py start
```

[按视频章节复现](https://github.com/conanmathnotes/pen-spin-lab/blob/main/EPISODE.md)　·　[重跑物理仿真](https://github.com/conanmathnotes/pen-spin-lab#重跑物理实验)　·　[Run the simulation](https://github.com/conanmathnotes/pen-spin-lab/blob/main/README.en.md#run-the-simulation)

如果你找到了让笔转得更稳的办法，欢迎[把种子、改动和结果贴出来](https://github.com/conanmathnotes/pen-spin-lab/issues)。<br>
Found a way to keep the pen spinning more reliably? [Share your seed, changes and results](https://github.com/conanmathnotes/pen-spin-lab/issues).
