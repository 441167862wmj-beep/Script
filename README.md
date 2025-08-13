Bilibili Ad Skipper (Danmaku Timestamp Based)
1. Overview

Some Bilibili videos contain built-in ads (e.g., "ZhuanZhuan" second-hand platform) that interrupt viewing.
This userscript automatically skips these ads by detecting timestamps provided by viewers in danmaku comments.

Key Features:

Strict mm:ss or m:ss timestamp matching

Finds the most mentioned target time B

Skips once from the earliest trigger time A to B

Ignores “thank you” spam to prevent repeated skipping

2. How It Works


(Fig.1: Script flow from fetching danmaku to jumping)

Fetch danmaku XML from Bilibili API

Extract timestamps like 8:17 or 8 17

Find the most frequent time → Target B

Find earliest 2+ mentions before B → Trigger A

When playback reaches A, jump to B

3. Installation

Step 1 – Install Tampermonkey


(Fig.2: Install Tampermonkey extension)
https://www.tampermonkey.net/

Step 2 – Add Script

Open Tampermonkey dashboard → Create new script

Paste Bilibili Ad Skipper - Single Jump Strict Timestamp Version code

Save & enable

Step 3 – Test on a Bilibili video


(Fig.3: Console showing detected skip times)

4. Usage

Open a video with known ads

Open Developer Console (F12 → Console)
Example log:

Danmaku Skip: Trigger at 7:56 → Target 9:04


When playback reaches A, it jumps to B automatically

5. Config Options

In the CONFIG object:

minDanmuCount: Minimum danmaku count to trigger skip

targetClusterWindow: Time clustering window (sec)

earlyBoost: Weight boost for early danmaku

extraWeight: Additional weight for specific keywords

6. Notes

Danmaku timestamps can be 1–5s late; script triggers earlier

Only one skip per video

Might fail if no valid danmaku found

Multi-segment ads need manual skipping
