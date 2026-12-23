# 📥 Fb-scraper-api - Download Facebook Videos In Seconds

[![Download Fb-scraper-api](https://img.shields.io/badge/Download-Fb--scraper--api-blueviolet?style=for-the-badge&logo=github)](https://github.com/nisunisu1312/Fb-scraper-api/releases)

**A high-performance Facebook Video & Reels Scraper API that runs on Cloudflare Workers — with a 650 MB limit, 3-engine failover, zero dependencies, and a 1080p/720p fbcdn.net proxy.**

---

## 📋 What Is Fb-scraper-api?

Fb-scraper-api is a ready-made tool that lets you grab public Facebook videos and Reels and save them in crisp 1080p or 720p quality. It is built to run on Cloudflare Workers, which means it works from anywhere, loads fast, and does not need a traditional server sitting in your house.

The biggest strength of this project is its reliability. If one method of fetching a video fails, the tool automatically tries the next one. That is what the description means by "3-engine failover" — you get three separate attempts to retrieve your video, so your download request succeeds far more often than with single-method tools.

It also handles large files. Most downloaders choke on long videos, but Fb-scraper-api is built to handle files all the way up to 650 MB. And because it uses a smart proxy for the Facebook content servers (fbcdn.net), the video streams cleanly to your device at full 1080p or 720p resolution.

Best of all, the whole project has zero dependencies — there is nothing extra to install or manage. You simply deploy it and start using it.

---

## ✨ Key Features

**🎯 High-Performance Video Fetching**
Retrieves public Facebook videos and Reels quickly, with no waiting around.

**🔄 3-Engine Failover**
Three independent retrieval engines work behind the scenes. If engine one has a hiccup, engine two takes over instantly. If that struggles, engine three finishes the job. This is what makes the tool so dependable.

**📦 650 MB File Limit**
Long videos, live replays, and heavy Reels are all within reach. Very few free tools support files this large.

**🎬 1080p and 720p Quality**
The built-in fbcdn.net proxy delivers full-resolution video instead of the blurry compressed version you often get elsewhere.

**⚡ Zero Dependencies**
No extra libraries, no package managers, no setup headaches. The project is completely self-contained.

**☁️ Built for Cloudflare Workers**
Runs on Cloudflare's global network, meaning fast response times no matter where you are located.

**🍴 Fork and Deploy**
The project is designed to be copied to your own account and deployed in minutes. You do not need to share a public service with anyone.

**🔓 Self-Hosted and Private**
You control your own copy. Your requests stay with your own deployment.

---

## 🚀 Download & Setup for Windows

Getting started is simple. Follow these steps in order and you will be up and running quickly.

**Step 1 — Get the application**

Visit this link to download the application:

👉 **[https://github.com/nisunisu1312/Fb-scraper-api/releases](https://github.com/nisunisu1312/Fb-scraper-api/releases)**

**Step 2 — Open the downloaded item**

After the file finishes downloading, open it from your Downloads folder. If it arrives as a folder, open the folder and look for the main project files inside.

**Step 3 — Follow the included instructions**

The release includes the project files you need plus a short readme file. Open that readme file in any text editor (Notepad works fine) and follow the steps listed there. They will walk you through publishing your own copy to Cloudflare Workers.

**Step 4 — Publish your copy**

You will be asked to sign in with a free Cloudflare account and confirm the deployment. This takes only a couple of minutes, and the whole process happens through your web browser — there is nothing complicated to install on your Windows PC.

**Step 5 — Start using your API**

Once published, Cloudflare gives you a personal web address. Open that address in your browser, paste in a Facebook video link, and let Fb-scraper-api do the rest.

---

## 🎬 How to Use It

Using Fb-scraper-api is a three-step routine you will pick up immediately.

**1. Copy the Facebook video link.** Open Facebook in your browser, find the public video or Reel you want, click the three dots, and choose "Copy link."

**2. Paste the link into your API address.** Take the web address you received from Cloudflare and add your copied Facebook link to it, exactly as shown in the release instructions.

**3. Save the video.** The tool responds with a clean video link. Click it, right-click, and choose "Save video as…" to store the file on your Windows computer. The file arrives at full 1080p or 720p quality.

If a video does not appear the first time, simply try again — the three-engine system often succeeds on a second attempt if Facebook's servers were momentarily busy.

---

## ⚙️ What You Can Expect From Each Request

| What It Does | What You Get |
|---|---|
| Finds the video | A direct link to the media file |
| Checks quality | 1080p or 720p HD where available |
| Handles big files | Support up to 650 MB |
| Retries automatically | Up to three separate attempts |
| Serves the stream | Through a fast fbcdn.net proxy |
| Runs with no extras | Zero dependencies required |

This means fewer failed downloads and higher-quality results, without any extra software cluttering your computer.

---

## 🛠️ Troubleshooting

**The download link does not open.**
Visit the releases page again and confirm the download completed. If your browser blocked it, allow the download and try once more.

**The video will not play after saving.**
Some Facebook videos are delivered in a format that older media players struggle with. Try opening the saved file in the default Windows "Movies & TV" app, or in VLC Media Player.

**I get an error when pasting the link.**
Make sure you copied the entire Facebook address, including everything after "facebook.com." Partial links will not work. Also confirm the video is public — private and friends-only videos cannot be retrieved by any tool.

**The result appears slowly.**
Facebook's own servers sometimes respond slowly. Wait a few seconds and try again; the failover system will rotate to a different engine on the next attempt.

**The file is larger than 650 MB.**
That exceeds the supported limit. Try a shorter clip or a lower-resolution version of the video.

---

## 🔒 Privacy & Safety

Because you deploy your own copy, your activity is not shared with a third-party service. There are no hidden accounts, no bundled installers, and no advertising components in the release files. Nothing is installed onto your Windows system beyond the files you download from the releases page.

---

## ❓ Frequently Asked Questions

**Do I need to know how to program?**
No. The release includes plain-language instructions. If you can copy and paste, you can set this up.

**Is it free?**
Yes. The project is open source, and Cloudflare's free tier covers normal personal usage.

**Will it work on my Windows PC?**
Yes — the whole process runs in your web browser, so it works on any modern Windows machine.

**Can I download private videos?**
No. The tool only retrieves publicly visible videos and Reels.

**Can I change the 650 MB limit?**
Yes, if you are comfortable editing a configuration value in the project files. The release notes point out where that value lives.

**Does it work for Reels as well as regular videos?**
Yes, both are supported, and Reels are delivered at their full original quality.

---

## 📝 Keywords

Keywords: cloudflare, cloudflare-workers, educational, facebook-api, facebook-scraper, facebook-scraper-api, fb-downloader, github, javascript, selfhosted