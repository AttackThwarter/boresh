# ✂️ برش (Boresh)

**تقسیم سریع، آفلاین و بدون افت کیفیت ویدیو و صوت — مستقیم در مرورگر شما.**

[![License: MIT](https://img.shields.io/badge/License-MIT-f4b942.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-2cc4b0.svg)](#)
[![Client-Side](https://img.shields.io/badge/Privacy-100%25%20Client--Side-8fa8ff.svg)](#)
[![Live Demo](https://img.shields.io/badge/Demo-GitHub%20Pages-ef6f8b.svg)](https://attackthwarter.github.io/boresh/)

**برش** یک ابزار تک‌فایله و بدون وابستگی برای تقسیم فایل‌های ویدیویی و صوتی به چند بخش است. تمام پردازش‌ها به‌صورت کامل روی دستگاه خودتان انجام می‌شود و هیچ فایلی به هیچ سروری آپلود نمی‌شود.

---

## ✨ ویژگی‌ها

- **حفظ کامل حریم خصوصی:** ۱۰۰٪ سمت کاربر (Client-Side)؛ فایل‌ها هرگز از سیستم شما خارج نمی‌شوند.
- **برش فوری و بدون افت کیفیت (Lossless):** بدون نیاز به انکود مجدد برای فرمت‌های:
  - **MP4 / M4A / MOV** (تجزیه مستقیم ساختار باکس‌های ISO BMFF و برش روی نزدیک‌ترین Keyframe)
  - **MP3** (برش دقیق روی مرز فریم‌های MPEG با رد کردن هدر ID3 و Xing/Info)
  - **AAC (ADTS)** (برش دقیق روی مرز فریم‌های ADTS با رد کردن تگ‌های ID3)
  - **WAV** (برش مستقیم نمونه‌های PCM با تولید هدر استاندارد ۴۴ بایتی)
- **تبدیل فرمت صوتی سریع و آفلاین (بدون نیاز به پخش کامل فایل):** تبدیل سریع به **M4A (AAC)**، **AAC (ADTS)**، **OGG (Opus)** (با `WebCodecs AudioEncoder`) و **WAV** (با `Web Audio API`)، همراه با پشتیبانی جایگزین از `MediaRecorder API`.
- **جداسازی و ترکیب آنی صدا و ویدیو:**
  - جداسازی فوری صدای ویدیو (خروجی `.m4a` بدون انکود مجدد برای MP4/MOV)
  - حذف فوری صدا از ویدیو (ویدیوی بی‌صدا بدون انکود مجدد)
  - ترکیب یا جایگزینی فوری صدا روی ویدیو (MP4/MOV با صداهای M4A/AAC یا تبدیل سریع سایر فرمت‌ها)
- **تغییر نام دلخواه هر بخش:** نام پیش‌فرض خودکار برای هر بخش همراه با امکان ویرایش مستقیم نام فایل پیش از برش و پیش از دانلود.
- **دو روش تقسیم:**
  - بر اساس **تعداد بخش‌ها** (از ۲ تا ۲۰۰ بخش)
  - بر اساس **مدت زمان هر بخش** (به ثانیه)
- **پیش‌نمایش بصری:** نمایش نوار زمان رنگی، جدول بازه‌های زمانی و حجم تقریبی هر بخش پیش از شروع برش.
- **دانلود تکی یا یکجا:** امکان دانلود جداگانه هر بخش یا دانلود همه بخش‌ها با یک کلیک.
- **تک‌فایله و قابل اجرا به‌صورت آفلاین:** کل برنامه در یک فایل [`index.html`](index.html) بدون هیچ کتابخانه خارجی یا نیاز به نصب.

---

## 🚀 نحوه استفاده

### ۱. اجرای آنلاین
کافی است نسخه میزبانی‌شده روی GitHub Pages را باز کنید:

👉 **[https://attackthwarter.github.io/boresh/](https://attackthwarter.github.io/boresh/)**

### ۲. اجرای آفلاین روی سیستم خودتان
ریپازیتوری را کلون کنید (یا فایل `index.html` را دانلود کنید) و مستقیماً در مرورگر (Chrome، Edge، Firefox، Safari) باز کنید:

```bash
git clone https://github.com/AttackThwarter/boresh.git
```

---

## 🛠️ جزئیات فنی

| فرمت | روش برش | سرعت | افت کیفیت |
| :--- | :--- | :--- | :--- |
| **MP4 / M4A / MOV** | موتور داخلی ISO BMFF (`ftyp` / `moov` / `mdat`) | فوری | ندارد |
| **MP3** | موتور داخلی فریم‌یاب MPEG | فوری | ندارد |
| **AAC (ADTS)** | موتور داخلی فریم‌یاب ADTS | فوری | ندارد |
| **WAV** | برش مستقیم RIFF/WAVE PCM | فوری | ندارد |
| **تبدیل صوتی (M4A / AAC / OGG / WAV)** | `WebCodecs AudioEncoder` / `Web Audio API` (آفلاین) | سریع (غیرهم‌زمان با پخش) | بسته به کدک خروجی |
| **سایر فرمت‌های ویدیویی** | `MediaRecorder` | هم‌زمان با پخش | بسته به کدک خروجی |

> **نکته درباره MP4:** در حالت برش بدون انکود مجدد، شروع هر بخش روی نزدیک‌ترین Keyframe قبلی قرار می‌گیرد تا خروجی بدون خرابی تصویر پخش شود؛ بنابراین ممکن است مرز بخش‌ها چند ثانیه جابه‌جا شود. همچنین حداکثر حجم هر بخش خروجی در MP4 برابر ۴ گیگابایت است.

---

## 🌐 English Summary

**Boresh** (Persian for *"Cut"*) is a zero-dependency, single-file, RTL Persian web application for splitting video and audio files directly in the browser with 100% privacy.

- **Instant Lossless Splitting** implemented in pure JavaScript for **MP4 / M4A / MOV** (ISO BMFF parser), **MP3** (MPEG frame slicer), **AAC (ADTS)** (ADTS frame slicer), and **WAV** (RIFF PCM slicer).
- **Fast Offline Audio Conversion** via `WebCodecs AudioEncoder` (**M4A/AAC**, **ADTS AAC**, **OGG Opus**) and `AudioContext` (**WAV**), without waiting for real-time playback, plus `MediaRecorder` fallback.
- **Instant Audio/Video Demux & Mux:** Extract audio from video, mute video, or attach/replace audio on an MP4/MOV video instantaneously.
- **Customizable Per-Part Filenames:** Editable filenames for every part before cutting and before downloading.
- **Split by Part Count** (2–200) or **Segment Duration** (seconds), with a visual timeline preview and batch download.
- **Offline Ready:** Just open [`index.html`](index.html) in any modern browser.

---

## 📄 لایسنس (License)

این پروژه تحت لایسنس **[MIT](LICENSE)** منتشر شده است. استفاده، تغییر و توزیع آن با ذکر منبع آزاد است.
