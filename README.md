# AI Trending Archive

A daily, deduplicated archive of AI projects on GitHub Trending, with monthly history and JSON snapshots.

[![Daily Github Trending](https://github.com/zengzzzzz/ai-trending-archive/actions/workflows/schedule_daily.yml/badge.svg)](https://github.com/zengzzzzz/ai-trending-archive/actions/workflows/schedule_daily.yml)

**[Browse this month's projects](#new-this-month)** · **[Monthly archives](archived/README.md)**

Browse directly on GitHub. Projects are listed once, in the month they were first discovered.

Updated: **2026-12-04 (UTC+8)** · **96** projects archived · **2** new this month · **48** found today

[Monthly Archives](archived/README.md)

## New This Month

* 【2026-12-04】[jiwoochris/artex-global](https://github.com/jiwoochris/artex-global) - Global edition of ARTEX — an LLM multi-agent autonomous penetration-testing framework. English default, switchable to Korean/Chinese/Spanish/Japanese. For authorized, defensive and detection use only. (upstream: Autumn-27/ARTEX, AGPL-3.0)  
  `Go` · LLMs & Generative AI · ![Stars](https://img.shields.io/github/stars/jiwoochris/artex-global?style=social)

* 【2026-12-02】[chrisryugj/kordoc](https://github.com/chrisryugj/kordoc) - 📄 한국 공문서를 AI가 읽고 쓰게 합니다. HWP·HWPX·PDF·오피스·스캔 이미지를 Markdown으로, Markdown을 HWPX 공문서로 바꾸고 양식 채우기·신구대조·서식 보존 편집까지. 라이브러리·CLI·MCP 서버 \| Korean documents for AI: HWP, HWPX, PDF, Office and scans to Markdown, and Markdown back to HWPX. Library, CLI and MCP server.  
  `TypeScript` · AI Agents & Developer Tools · ![Stars](https://img.shields.io/github/stars/chrisryugj/kordoc?style=social)

<details>
<summary>How it works, configuration, and running your own archive</summary>

## Features

- Daily updates at **09:00 (UTC+8)** with GitHub Actions.
- Daily Trending lists for all languages, Go, Python, JavaScript, Java, C, C++, and TypeScript.
- AI projects across multiple languages, including LLMs, agents, machine learning, and model infrastructure.
- Deduplicated entries with first-seen dates, monthly archives, and daily JSON snapshots.
- No API keys or third-party dependencies required.

## Getting Started

Requires Python **3.12+**.

```bash
git clone https://github.com/zengzzzzz/ai-trending-archive.git
cd ai-trending-archive
python scraper.py
```

Edit `config.json` to customize languages, keyword filters, and repository inclusion or exclusion. Use `--since weekly` or `--since monthly` for other Trending periods.

Projects are filtered by repository names and descriptions, so results may include false matches or miss relevant projects. Original project descriptions are preserved.

## Automation

Run **Actions → Daily Github Trending → Run workflow** for a manual update. Run **Actions → Monthly Github Trending Archive → Run workflow** to archive completed months. Monthly archiving runs at **08:00 (UTC+8) on the first day of each month**; projects are listed once by their first-seen month.

Edit `README.template.md` to change this page. Run `python -m unittest discover -s tests -v` to test locally.

</details>
