# PUREFAITH Subtitle Workflow

**Edit the English. Keep the original timecodes.**

A Chinese-to-English subtitle workflow for PUREFAITH factory and product videos. It puts the draft into Excel for review, then writes the approved English back to an SRT without moving the original cue IDs or timestamps.

`Chinese SRT → AI draft → bilingual Excel review → English SRT`

## What it delivers

| File | What it is for |
| --- | --- |
| `bilingual-review.xlsx` | Compare the Chinese source and English draft, and edit the English in a separate column. |
| `final.en.srt` | Import the reviewed English subtitles back into the edit, on the original timecodes. |
| `delivery-report.json` | Check that the delivery passed its validation steps. |

The AI drafts the English; a reviewer still makes the call on meaning and terminology. The scripts build, validate and export the files. They are not a standalone translation model.

## Start here

- **Just want to see how it works?** [Read the case study with synthetic examples](https://github.com/Mifaiyang/srt-zh-en-subtitle-translator/blob/main/docs/CASE_STUDY.md).
- **Using the PUREFAITH package?** Open the [skill guide](srt-zh-en-subtitle-translator-portable-20260824-092926/srt-zh-en-subtitle-translator/SKILL.md), then follow the [simple delivery walkthrough](srt-zh-en-subtitle-translator-portable-20260824-092926/srt-zh-en-subtitle-translator/references/protocols/simple-delivery.md). It requires Python 3.10+ and `openpyxl` for Excel output.

## 中文简介

给纯信科技工厂和产品视频做英文字幕：先在 Excel 里对照审校，再把确认后的英文写回 SRT。只改字幕文字，保留原有序号和时间轴。想先看示例，可以从上面的合成案例入手。
