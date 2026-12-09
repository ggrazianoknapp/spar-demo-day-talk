# Can an open model stand in for a closed one?

Slides for the SPAR Fall 2026 Demo Day lightning talk (5 minutes, 19 December 2026).
Giuseppe Graziano and Tianqin Meng, mentored by John Yan and Yuqi Sun.

**Present it:** https://ggrazianoknapp.github.io/spar-demo-day-talk/

- Arrow keys, space or a clicker to move; `F` for full screen; `N` for speaker notes.
- Slides 1-10 are the talk (black-box half, then white-box half); slides 11-18 are backup for questions.
- `slides.pdf` is the same deck as a PDF, in case the internet fails on the day.

The numbers match the final report (9 December 2026). The black-box slides read `report_data.json`, made by
`gigi/3-forensics/phase2/talk_poster_9dec/talk_poster_data.py` in
[yanjo115/hermeneutics-spar2026](https://github.com/yanjo115/hermeneutics-spar2026): three authors (DeepSeek V4 Pro,
GPT-OSS-120B, GLM-5.3) distilled into Qwen3.6-27B, tested on 6 held-out tasks plus a control, and the earlier round's
reasoning comparison on the three tasks held out in both rounds. White-box numbers are the ones printed on Tianqin's
charts in `tianq/experiments/internal_readout_gap/report/`. To rebuild after new results:

```
cp <repo>/gigi/3-forensics/phase2/talk_poster_9dec/talk_poster_data.json report_data.json
python3 build.py        # refreshes index.html
```

Edit `template.html`, never `index.html` (it is generated). The 4 December version of `slides.pdf` is in `archive/`.
