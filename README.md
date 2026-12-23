<h2 align="center">
    <br>
    灵渠 Lingqu — one-api (community revival)
    <br>
    ✨ Access all LLM through the standard OpenAI API format, easy to deploy & use ✨
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-lingqu">Why Lingqu</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---

**Why Lingqu (灵渠)?** The Lingqu Canal, cut in 214 BC, joined two rivers that had never met — and two great water systems of China flowed as one. A unified LLM gateway does the same: many upstream providers, one channel, one standard. The name honors the tool's essence.

This is a **community revival** of [one-api](https://github.com/songquanpeng/one-api) — the OpenAI-compatible API gateway that fronts dozens of LLM providers behind a single endpoint, with token-based quota, channel load balancing, and a built-in management UI.

The upstream project has been effectively dormant: the last commit to `main` was February 2025, the last release v0.6.10 shipped February 2025, and **100 pull requests** sat unreviewed while 941 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `8df4a26` (2025-02-21), preserving full history and the original MIT license.
- **Triage**: all 100 open pull requests were reviewed and triaged; same-problem clusters are being merged into the best implementation, security fixes land first (DEBUG-mode rate-limit bypass, negative quota deduction, redemption-code race conditions, hardcoded credentials).
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
docker run --name lingqu -d --restart always \
    -p 3000:3000 \
    -e TZ=Asia/Shanghai \
    -v /home/ubuntu/data/lingqu:/data \
    lingqu/lingqu:latest
```

All OpenAI-compatible clients keep working unchanged — point them at your Lingqu deployment instead of `api.openai.com`, and route to OpenAI, Claude, Gemini, and dozens more through one key, one billing view, one quota system.

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. See the triage notes in the repository discussions for how same-problem clusters are merged.

## Acknowledgments

one-api was created by [JustSong (songquanpeng)](https://github.com/songquanpeng) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [MIT License](LICENSE). Upstream copyright and license are preserved in full.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## FAQ

**What is lingqu?**
# Revival status (lingqu) — 灵渠 Lingqu — one-api (community revival). It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
# 安装与使用见 README 快速开始节
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
