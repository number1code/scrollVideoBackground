# Video Scroll Scrubbing with Anime.js 🚀

This repository contains a self-contained HTML file that demonstrates a popular and powerful web effect: controlling the playback of a background video by scrolling down the page. This technique, often called "scroll scrubbing," is used by major brands like Apple to create immersive product showcases and narrative-driven landing pages.

---

### ✨ Key Features

*   **Smooth Scroll-Controlled Playback:** The video's frames advance and rewind in direct response to the user's scroll position.
*   **Performance Optimized:** Uses `requestAnimationFrame` to ensure the scroll handler is efficient and doesn't cause layout thrashing.
*   **Robust Loading State:** Implements a loading screen that waits for the video to be fully ready (`canplaythrough`) before enabling scrolling, preventing a broken user experience.
*   **Race Condition Proof:** The final implementation uses a "lazy initialization" pattern to avoid common timing issues with browser layout rendering.
*   **Self-Contained:** The entire effect is achieved in a single HTML file with no build tools required, making it easy to understand and dissect.

---

### 🧠 How It Works: The Core Logic

The effect is achieved by cleverly linking the page's scroll percentage to the progress of a paused `anime.js` timeline.

1.  **CSS Setup:** The `<video>` element is set to `position: fixed` to lock it to the viewport. The `<body>` is given a large height (e.g., `400vh`) to create a scrollable area. The text content scrolls normally over the fixed video.

2.  **Video Loading:** The script waits for the video's `canplaythrough` event. This is a reliable indicator that the browser has downloaded enough data to play the entire video without buffering. During this time, a loading screen is shown, and scrolling is disabled.

3.  **Lazy Initialization (The Key to Stability):** To prevent a race condition where the browser hasn't calculated the full scrollable height of the page yet, the `anime.js` timeline is **not** created immediately. Instead, we wait for the user's very first scroll event.

4.  **On First Scroll:**
    *   The code checks if the `timeline` object exists. It doesn't.
    *   It now creates a new `anime.js` timeline that is set to `autoplay: false`.
    *   This timeline animates a simple JavaScript object (a "dummy object") from a value of `0` to the video's total `duration`.
    *   The timeline's `update()` callback is used to sync the video's `currentTime` with the value of the dummy object's property on every frame of the animation.

5.  **On Every Subsequent Scroll:**
    *   The `timeline` object now exists, so the initialization step is skipped.
    *   The code calculates the user's scroll position as a percentage from 0% (top of the page) to 100% (bottom of the page).
    *   It then uses `timeline.seek()` to jump the paused animation to that exact percentage of its total duration. This triggers the `update()` callback, which in turn sets the correct video frame.

---

### 🛠️ Getting Started

1.  Clone this repository.
2.  Open the `version2.html` file.
3.  In the `<video>` tag, replace the placeholder paths with the paths to your own video files. For best results, provide both `.webm` and `.mp4` formats for most browser compatibility.
    ```html
    <video id="video-background" muted playsinline preload="auto">
        <source src="path/to/your-video.webm" type="video/webm">
        <source src="path/to/your-video.mp4" type="video/mp4">
    </video>
    ```
4.  Open the `version2.html` file in your web browser.

---

### ⚠️ Challenges & Solutions: The Path to Smoothness

Achieving a perfectly smooth scrub is harder than it looks. This project overcame several common issues:

*   **Problem:** The video was choppy or stuttered when scrolling.
    *   **Solution:** The video file itself must be properly encoded. The key is to **increase the frequency of keyframes (I-frames)**. Using a tool like FFmpeg to set a keyframe every 15 frames (`-g 15`) makes it much easier for the browser to "seek" to a specific time, dramatically improving smoothness.

*   **Problem:** The video playback was erratic, jumping to the end and stuttering back to the beginning.
    *   **Solution:** This was caused by a **race condition**. The loading screen disabled the scrollbar, and the script was trying to calculate the page's total scroll height *before* the browser had finished re-enabling the scrollbar and recalculating the layout. This resulted in an incorrect initial height of `0`. The final "lazy initialization" pattern solves this by waiting for the first actual scroll event, guaranteeing the layout is stable.

---

This repository serves as a robust template for anyone looking to implement this popular and engaging web animation technique.
