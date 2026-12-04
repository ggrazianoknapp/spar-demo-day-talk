# Can an open model stand in for a closed one?

Slides for the SPAR Fall 2026 Demo Day lightning talk (5 minutes, 19 December 2026).
Giuseppe Graziano and Tianqin Meng, mentored by John Yan and Yuqi Sun.

**Present it:** https://ggrazianoknapp.github.io/spar-demo-day-talk/

- Arrow keys, space or a clicker to move; `F` for full screen; `N` for speaker notes.
- Slides 1-10 are the talk (black-box half, then white-box half); slides 11-16 are backup for questions.
- `slides.pdf` is the same deck as a PDF, in case the internet fails on the day.

The numbers come from the result files in
[yanjo115/hermeneutics-spar2026](https://github.com/yanjo115/hermeneutics-spar2026) (phase 2: DeepSeek V4 Pro and
GPT-OSS 120B distilled into Qwen3.6 27B, tested on 6 held-out tasks; white-box numbers are the ones printed on
Tianqin's charts in `tianq/experiments/internal_readout_gap/report/`). To rebuild after new results:

```
python3 build.py chart_data.json tq_chart_data.json   # black-box and white-box numbers; refreshes talk_data.json and index.html
```

Edit `template.html`, never `index.html` (it is generated).
