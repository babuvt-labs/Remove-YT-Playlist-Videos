# YouTube Watch Later Cleaner

This guide helps you safely remove all videos from your **YouTube "Watch Later"** playlist using a stable, non-aggressive script.

---

## ⚠️ Notes
- This method is **safe and slower** (recommended for large playlists)
- Works on **desktop browsers only (Chrome / Edge)**
- No need to handle unavailable videos separately
- YouTube does not provide a bulk remove option

---

## 🚀 Steps

### 1. Open Watch Later Playlist
- Go to: https://www.youtube.com/playlist?list=WL
- Scroll down for a while to load more videos

---

### 2. Open Developer Console
- Press **F12**
- Go to the **Console** tab

---

### 3. Paste and Run Script

```javascript
(async function () {
  console.log("Starting to clean Watch Later...");

  async function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  while (true) {
    let menuButtons = document.querySelectorAll('ytd-playlist-video-renderer #button[aria-label="Action menu"]');

    if (menuButtons.length === 0) {
      console.log("No more videos found. Try scrolling.");
      break;
    }

    for (let btn of menuButtons) {
      btn.click();
      await sleep(500);

      let removeBtn = Array.from(document.querySelectorAll('ytd-menu-service-item-renderer'))
        .find(el => el.innerText.includes('Remove from Watch later'));

      if (removeBtn) {
        removeBtn.click();
        await sleep(500);
      }
    }

    window.scrollBy(0, 1000);
    await sleep(1500);
  }

  console.log("Finished cleaning Watch Later.");
})();
