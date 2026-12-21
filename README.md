# 12 次调用都成功，这笔采购能批吗？

[案例源码和复现说明](https://github.com/YoungsGao/AVA/tree/79d35ebadade3aaa3588b728a20f4b1297f4a2f8/examples/industry-cases/agent-procurement-reliability) · [AVA #1130](https://github.com/antvis/AVA/issues/1130) · [贡献 PR](https://github.com/antvis/AVA/pull/1183)

**从一笔重复订单出发，追到 10 次漏判。** 按上游仿真规则还原市场，发现其中 5 次在批准时仍选对了供应商。第 104 行以每件 171 分成交，低于验收时的最低市价 173 分。未通过供应商比价不意味着多付货款。

- [观看 118 秒演示](https://github.com/YoungsGao/AVA/raw/refs/heads/codex/ava-1130-demo/AVA-1130.mp4)。中文解说与字幕，使用 [MeloTTS](https://github.com/myshell-ai/MeloTTS) 和 [sherpa-onnx](https://k2-fsa.github.io/sherpa/onnx/tts/pretrained_models/vits.html) 本地合成语音。
- [下载离线回放](https://github.com/YoungsGao/AVA/raw/refs/heads/codex/ava-1130-demo/AVA-1130-replay.html)。保存为 HTML，用浏览器打开。在「价格轨迹」切换审批前和验收，再到「策略对照」点「6 笔较低」和「4 笔较高」，比较第 104 行和第 108 行的订单。在「压力测试」试试批准后才变价。
- [下载案例包](https://github.com/YoungsGao/AVA/raw/refs/heads/codex/ava-1130-demo/AVA-1130-case.zip)。解压后进入案例目录，用 Python 3.10+、Node.js 22.13+ 与 npm 运行 `python verify.py --install`，可从头核验 10 条查询的 263 行结果。无需模型密钥。

![两次报价相同、验收相反的采购](https://raw.githubusercontent.com/YoungsGao/AVA/79d35ebadade3aaa3588b728a20f4b1297f4a2f8/examples/industry-cases/agent-procurement-reliability/preview.png)

数据与调价机制来自 Fahad Hafeez (2026) 的 [Agent Recovery Bench](https://huggingface.co/datasets/fahadhafeezofficial/agent-recovery-bench)。保留全部 384 条采购仿真记录的分析字段及 12 份初始市场配置。受控实验不代表真实生产故障率。[上游 MIT 许可](ARB-LICENSE) · [来源和加工说明](https://github.com/YoungsGao/AVA/blob/79d35ebadade3aaa3588b728a20f4b1297f4a2f8/examples/industry-cases/agent-procurement-reliability/DATA.md)
