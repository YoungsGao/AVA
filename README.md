# 12 次调用都成功，这笔采购能批吗？

[案例源码和复现说明](https://github.com/YoungsGao/AVA/tree/43f3e24bed2e57fb9d774aec6b0c7209295025e8/examples/industry-cases/agent-procurement-reliability) · [AVA #1130](https://github.com/antvis/AVA/issues/1130)

- [下载离线回放](https://github.com/YoungsGao/AVA/raw/refs/heads/codex/ava-1130-demo/AVA-1130-replay.html)。保存后用浏览器打开，四个视图均可离线交互。
- [观看带中文字幕的演示](https://github.com/YoungsGao/AVA/raw/refs/heads/codex/ava-1130-demo/AVA-1130.mp4)，时长约 82 秒。
- [下载可复现的案例包](https://github.com/YoungsGao/AVA/raw/refs/heads/codex/ava-1130-demo/AVA-1130-case.zip)。解压后进入案例目录，使用 Python 3.10+、Node.js 22.13+ 和 npm，执行 python verify.py --install。

数据来自 Fahad Hafeez (2026) 的 [Agent Recovery Bench](https://huggingface.co/datasets/fahadhafeezofficial/agent-recovery-bench)，保留全部 384 条采购仿真记录的分析字段。脚本智能体的受控实验结果不能代表真实生产故障率。[数据许可全文](ARB-LICENSE)
