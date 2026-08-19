# Open IPTV Index: Free & Public M3U Playlist Directory

Welcome to the official repository documentation for **Free Popular IPTV Playlist**, an open-source hub, discovery framework, and setup guide built to provide access to over 12,000 legal, free-to-air public domain television streams globally. 

Rather than hosting or serving video files directly, this project provides a curated index layer and step-by-step documentation for parsing M3U and M3U8 network playlists into popular media applications like VLC, Kodi, IPTV Smarters Pro, and TiviMate.

Access the live web directory here: http://freepopulariptvplaylist.com/

<img width="1349" height="632" alt="Screenshot 2026-08-18 202439" src="https://github.com/user-attachments/assets/82c32c03-4bb7-480a-90cb-5300e6b621f9" />
---

## Technical Specifications & Overview

This system aggregates public-domain channels and open-source stream catalogues—including core data from the community-driven `iptv-org` and `Free-TV` repositories—organizing them into lightweight, regional, and categorized sub-lists for optimal client-side rendering.

| Specification Property | Technical Detail |
| :--- | :--- |
| **Primary Directory** | http://freepopulariptvplaylist.com/ |
| **Supported Protocols** | M3U, M3U8, HLS (HTTP Live Streaming) |
| **Total Indexed Channels** | 12,000+ Streams |
| **Supported Languages** | 190+ Global Dialects & Languages |
| **Primary Categories** | News, Sports, Movies, Music, Kids, Documentary, Religious, Entertainment, Comedy, Family, Education, General |
| **Licensing Model** | Unlicense / Public Domain Directory |
| **Authentication Requirement** | None (No Login, No Account, No Registration) |
| **Compatible OS Platforms** | Android TV, Fire OS, Windows, macOS, Linux, iOS, WebOS, Tizen |

<p align="center">
  <img src="https://github.com/user-attachments/assets/a94b0949-bc6c-4eac-9d70-c057049cada8" alt="a5a0661ca71749ecaa49c9a8e9bd2590 (1) (1)" width="500" />
</p>
---

## Primary Playlist M3U Sources

You can plug any of the following centralized playlist URLs directly into your preferred media player:

* **Global Master Index (12,000+ Channels):**  
  `https://iptv-org.github.io/iptv/index.m3u`
* **Curated HD-Only Playlist:**  
  `https://raw.githubusercontent.com/Free-TV/IPTV/master/playlist.m3u8`
* **Language-Grouped Index (190+ Languages):**  
  `https://iptv-org.github.io/iptv/index.language.m3u`

---

## Geographic & Categorical Filtering

For low-powered devices—such as older Smart TVs, Amazon Firesticks, or budget Android boxes—parsing a full 12,000-channel playlist can strain device RAM and slow down navigation. To resolve this, the directory provides pre-filtered M3U subsets.

### 1. Country-Specific Feeds
Regional feeds filter global indexes down to channels broadcasting exclusively within a single territory. 
* **Supported Regions:** United States (US), United Kingdom (GB), India (IN), Pakistan (PK), Germany (DE), France (FR), Canada (CA), Australia (AU), Brazil (BR), Mexico (MX), Italy (IT), Spain (ES), Russia (RU), Japan (JP), South Korea (KR), Türkiye (TR), Saudi Arabia (SA), United Arab Emirates (AE), Netherlands (NL), Sweden (SE), Indonesia (ID), Philippines (PH), Argentina (AR), Egypt (EG).
* *Note:* Certain broadcast streams are geo-restricted by their native networks; using a localized network connection may be required for specific regional streams.

### 2. Category-Specific Slices
Playlists can be filtered down into twelve dedicated genres to speed up channel list load times:
* **News & General Broadcasts**
* **Sports & Live Events**
* **Movies & Entertainment**
* **Music & Radio Stations**
* **Kids & Educational Programming**
* **Documentary, Family & Religious Channels**

---

## Setup Instructions: Configuring Players in 3 Minutes

An M3U playlist is simply a text document containing network paths to live HLS video streams. Below are setup instructions for common platforms.

### Configuring VLC Media Player (Desktop)
1. Launch **VLC Media Player** on Windows, macOS, or Linux.
2. Navigate to **File → Open Network** (or press `Ctrl+N` / `Cmd+N`).
3. Paste your selected M3U URL into the URL field.
4. Click **Open**. VLC will parse the playlist and load channel links automatically.
5. *Optional:* Go to **File → Save Playlist** (`Ctrl+S`) to save the list locally for future sessions.

### Configuring Mobile & Smart TV Apps (TiviMate & IPTV Smarters)
1. Open your player application on Firestick, Android TV, or mobile device.
2. Select **Add Playlist** and choose **M3U URL / File** as the source type.
3. Paste the M3U address into the URL input field.
4. Allow the application 10 to 30 seconds to parse channel metadata and group categories into folders.

<img width="1349" height="631" alt="Screenshot 2026-08-20 000357" src="https://github.com/user-attachments/assets/4b3bbc52-04d9-4381-9740-c2f95b4345fb" />
---

## System Architecture & FAQs

### What is an M3U playlist?
An M3U file is a text-based media playlist format. It does not contain actual video files; instead, it contains pointers (web URLs) to publicly accessible stream endpoints hosted by networks.

### Is using a [Free Popular IPTV Playlist](http://freepopulariptvplaylist.com/) legal?
Yes. The index points exclusively to free-to-air, public domain, and unencrypted web broadcasts. It operates as an open discovery directory and does not host, re-stream, or re-transmit copyrighted material.

### Why do certain streams go offline?
Public web streams can disconnect due to temporary server congestion, channel owner CDN updates, or regional geo-blocking. Because these lists are community-maintained, dead links are continually pruned and updated via GitHub pull requests.

### How are new channels added?
Because the directory draws from community repositories, users can submit new stream URLs or update metadata by opening a Pull Request directly against the official `iptv-org/iptv` project.

---

*Disclaimer: This repository serves strictly as a documentation and configuration guide for open-source media lists. It is not affiliated with any hardware manufacturer or media distributor.*
