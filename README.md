# 🎬 YouTube Comment Sentiment Analyzer

> Paste a YouTube link and get an instant read on how viewers are reacting.

The tool fetches up to **600 comments** from a video, filters out noise, and sorts the rest into **Positive**, **Negative**, or **Neutral** using [VADER](https://github.com/cjhutto/vaderSentiment), a sentiment model built specifically for social media text.

## ✨ Features

- 📊 **Sentiment breakdown** of Positive, Negative, and Neutral comments
- 📈 **Average polarity score** for a quick overall mood check
- 🚫 **Automatic filtering** of the uploader's own replies, link-only comments, and mostly-emoji comments
- ⚡ **Simple web interface** that runs locally in your browser

## ⚙️ Setup

You'll need to add a YouTube API key before the app can read comments.

| Step | What to do |
|------|------------|
| 1 | Create a key in the Google Cloud Console |
| 2 | Save it in your `.env` file |
| 3 | Run the app and open `localhost:5000` |

### 🔑 Get a YouTube API Key

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and sign in with your Google account.
2. Create a new project if prompted. The name doesn't matter, so something like `Comment Analyzer` works.
3. Search for **YouTube Data API v3** in the top search bar, open it, and click **Enable**.
4. Open the **Credentials** tab in the left sidebar, click **+ Create Credentials**, and choose **API Key**.
5. Copy the key that appears.

### 📝 Add Your Key to the `.env` File

1. Open the project folder.
2. Find the `.env` file, or create a new one with that exact name.
3. Open it in Notepad. You'll see a line that reads:

   ```env
   YOUTUBE_API_KEY=YOUR_API_KEY_HERE
   ```

4. Replace `YOUR_API_KEY_HERE` with the key you copied.
5. Save the file with **Ctrl + S** and close Notepad.

> 🔒 **Keep this file private.** It contains your key, so don't share it or upload it anywhere public.
