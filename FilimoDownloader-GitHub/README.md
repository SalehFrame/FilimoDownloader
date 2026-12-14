<div align="center">

# FilimoDownloader

**دانلود فیلم و سریال از فیلیمو**

نسخه `v2.0.0` · Go · Windows / Linux / macOS

[![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-111111?style=flat-square)](https://github.com/SalehFrame/FilimoDownloader)
[![License](https://img.shields.io/badge/License-MIT-3DDC97?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/Version-v2.0.0-111111?style=flat-square)](https://github.com/SalehFrame/FilimoDownloader/releases)
[![GitHub](https://img.shields.io/badge/GitHub-SalehFrame-111111?style=flat-square&logo=github)](https://github.com/SalehFrame)

ابزار خط فرمان برای دانلود فیلم و سریال از [فیلیمو](https://www.filimo.com) با انتخاب کیفیت، چند زبان صوتی و زیرنویس.

[مخزن](https://github.com/SalehFrame/FilimoDownloader) · [انتشارها](https://github.com/SalehFrame/FilimoDownloader/releases) · [سازنده](https://github.com/SalehFrame)

</div>

---

## قابلیت‌ها

- دانلود فیلم با کیفیت‌های 360p / 480p / 720p / 1080p
- دانلود قسمت سریال
- دانلود همزمان چند زبان صوتی
- دانلود همزمان چند زیرنویس و embed در فایل نهایی
- ادامه دانلود قطع‌شده
- حذف خودکار فایل‌های موقت بعد از ساخت خروجی
- تاریخچه دانلودها
- بافر بهینه‌شده و تلاش مجدد خودکار

---

## پیش‌نیازها

قبل از اجرا، Go و FFmpeg باید نصب باشند.

### Go

برنامه با Go نوشته شده و برای ساخت فایل اجرایی به آن نیاز است.

**Windows**

1. از [go.dev/dl](https://go.dev/dl/) فایل نصب ویندوز را دانلود کنید.
2. نصب را کامل کنید.
3. یک ترمینال جدید باز کنید و اجرا کنید:

```bash
go version
```

**Linux (Ubuntu/Debian)**

```bash
sudo apt update
sudo apt install golang-go
```

**macOS**

```bash
brew install go
```

### FFmpeg

FFmpeg برای ترکیب ویدیو، صدا و زیرنویس استفاده می‌شود.

**Windows**

1. از [ffmpeg.org/download.html](https://ffmpeg.org/download.html) نسخه ویندوز را بگیرید.
2. فایل را مثلاً در `C:\ffmpeg` استخراج کنید.
3. مسیر `C:\ffmpeg\bin` را به PATH اضافه کنید.
4. در ترمینال جدید بررسی کنید:

```bash
ffmpeg -version
```

**Linux**

```bash
sudo apt update
sudo apt install ffmpeg
```

**macOS**

```bash
brew install ffmpeg
```

---

## نصب

آخرین نسخه را از [Releases](https://github.com/SalehFrame/FilimoDownloader/releases) بگیرید، یا سورس را کلون کنید:

```bash
git clone https://github.com/SalehFrame/FilimoDownloader.git
cd FilimoDownloader
```

**Windows**

```bat
build.bat
```

**Linux / macOS**

```bash
go build -ldflags="-X main.isProduction=true" -o FilimoDownloader ./cmd/FilimoDownloader
```

بعد از ساخت، فایل `FilimoDownloader.exe` در ویندوز یا `FilimoDownloader` در لینوکس و مک آماده است.

---

## دریافت توکن فیلیمو

برای استفاده باید اشتراک فعال فیلیمو داشته باشید.

1. وارد [filimo.com](https://www.filimo.com) شوید.
2. `F12` را بزنید تا DevTools باز شود.
3. به تب **Application** بروید.
4. از بخش **Cookies** مقدار `https://www.filimo.com` را انتخاب کنید.
5. مقدار **AuthV1** را کامل کپی کنید.

توکن در `data/ProfileDoc` ذخیره می‌شود و در اجراهای بعدی نیازی به وارد کردن دوباره نیست.

---

## استفاده

```bash
# اجرای تعاملی
FilimoDownloader.exe

# با شناسه محتوا
FilimoDownloader.exe -i 12345

# با آدرس کامل
FilimoDownloader.exe -i https://www.filimo.com/m/12345

# با توکن مستقیم، بدون ذخیره
FilimoDownloader.exe -t YOUR_TOKEN

# نمایش تاریخچه
FilimoDownloader.exe --history

# ساخت خروجی از پوشه دانلودشده قبلی
FilimoDownloader.exe -b Downloads/MovieName

# تعیین مسیر خروجی
FilimoDownloader.exe -i 12345 -o "D:\Movies\MyMovie"
```

### گزینه‌ها

| فلگ | توضیح |
|-----|--------|
| `-i`, `--id` | شناسه یا آدرس کامل محتوا |
| `-t`, `--token` | توکن احراز هویت |
| `-b`, `--build` | ساخت خروجی از پوشه دانلودشده |
| `-o`, `--output` | پوشه یا نام فایل خروجی |
| `-a`, `--author` | نمایش نام سازنده |
| `-v`, `--version` | نمایش نسخه برنامه |
| `-h`, `--help` | نمایش راهنما |
| `--history` | نمایش تاریخچه دانلودها |

---

## مراحل دانلود

```
1. نوع محتوا را انتخاب کنید
   1) Movie
   2) Series - Single episode

2. شناسه یا URL را وارد کنید

3. کیفیت ویدیو را انتخاب کنید
   1) 360p    2) 720p    3) 1080p

4. زبان صدا را انتخاب کنید
   مثال: 1,2 برای فارسی و انگلیسی

5. زیرنویس را انتخاب کنید
   مثال: 1,2 برای هر دو زیرنویس

6. دانلود شروع می‌شود

7. فرمت خروجی را انتخاب کنید
   1) MP4    2) MKV

8. فایل نهایی ساخته می‌شود
```

---

## ساختار پوشه

```
FilimoDownloader/
├── FilimoDownloader.exe
├── data/
│   ├── config.json
│   ├── ProfileDoc
│   └── download_history.json
└── Downloads/
    └── MovieName/
        ├── MovieName.mp4
        └── subtitle/
            ├── fa/subtitle.srt
            └── en/subtitle.srt
```

پوشه‌های موقت `video/` و `audio/` بعد از ساخت خروجی به‌صورت خودکار حذف می‌شوند.

---

## تنظیمات

فایل `data/config.json` بعد از اولین اجرا ساخته می‌شود:

```json
{
  "default_quality": "720p",
  "default_format": "mp4",
  "download_path": "Downloads",
  "max_threads": 2,
  "auto_open_folder": true,
  "show_info_before_dl": true
}
```

| کلید | توضیح |
|------|--------|
| `default_quality` | کیفیت پیش‌فرض |
| `default_format` | فرمت خروجی (`mp4` یا `mkv`) |
| `download_path` | مسیر پوشه دانلود |
| `auto_open_folder` | باز کردن پوشه بعد از دانلود |
| `show_info_before_dl` | نمایش اطلاعات محتوا قبل از دانلود |

---

## مشکلات رایج

**توکن نامعتبر**  
توکن منقضی شده است. دوباره از مرورگر کپی کنید، فایل `data/ProfileDoc` را حذف کنید و برنامه را اجرا کنید.

**FFmpeg پیدا نشد**  
FFmpeg را نصب کنید و مطمئن شوید در PATH قرار دارد. سپس `ffmpeg -version` را اجرا کنید.

**دانلود قطع شد**  
برنامه را دوباره اجرا کنید تا از همان نقطه ادامه دهد.

**زیرنویس دانلود نشد**  
بعضی محتواها زیرنویس ندارند. صفحه فیلیمو را بررسی کنید.

**خطا در ساخت برنامه**  
نصب Go را با `go version` بررسی کنید.

---

## مشارکت

Issue و Pull Request پذیرفته می‌شود.

1. پروژه را Fork کنید
2. یک Branch بسازید: `git checkout -b feature/AmazingFeature`
3. تغییرات را Commit کنید
4. Branch را Push کنید
5. Pull Request بفرستید

---

## مجوز

این پروژه تحت مجوز [MIT](LICENSE) منتشر شده است.

---

<div align="center">

**SalehFrame**  
Developer · Creative Designer

[github.com/SalehFrame](https://github.com/SalehFrame)

</div>
