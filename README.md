# YouTube Comment Sentiment Analyzer

This project is a user-friendly tool that automatically fetches comments from any YouTube video and analyzes their emotional tone. It uses Natural Language Processing (NLP) to categorize feedback into Positive, Negative, or Neutral sentiments, helping you quickly understand the overall audience reaction.

---

## How to Run the Project (Spoon-Feeding Instructions)

Follow these simple steps to get the application running on your computer:

### Step 1: Install Python (If you haven't already)
The project runs on a language called Python.
1.  Go to **[python.org](https://www.python.org/downloads/)** and download the latest version for Windows.
2.  **CRITICAL:** When you run the installer, look for a checkbox at the bottom that says **"Add Python to PATH"**. **Check this box.** (If you miss this, nothing else will work).
3.  Click "Install Now" and wait for it to finish.

### Step 2: Get your "Secret Key" from Google
YouTube requires a "key" to let the app read comments.
1.  Go to the **[Google Cloud Console](https://console.cloud.google.com/)**.
2.  Log in with your Gmail account.
3.  If it asks you to "Create a Project," do it. Give it any name like "My Analyzer."
4.  In the search bar at the very top, type **"YouTube Data API v3"** and click on it.
5.  Click the blue **"ENABLE"** button.
6.  Once enabled, click the **"Credentials"** tab on the left sidebar.
7.  Click **"+ CREATE CREDENTIALS"** at the top and select **"API Key"**.
8.  A box will pop up with a long string of letters and numbers. **Copy this key.**

### Step 3: Put the Key in your .env File
1.  Open the folder where your project is saved.
2.  Create a new file named `.env` in this folder (or find the one already there).
3.  Open the `.env` file with **Notepad**.
4.  You will see a line like this:
    `YOUTUBE_API_KEY=YOUR_API_KEY_HERE`
5.  Replace `YOUR_API_KEY_HERE` with the key you copied in Step 2.
6.  Press **Ctrl + S** to save the file and then close Notepad.

*Note: Do not share this file with anyone! It contains your private key.*

### Step 4: Open the "Command Prompt" in your Folder
This is where people usually get stuck, so follow this trick:
1.  Open the folder where your project files are (the ones like `app.py`, `requirements.txt`).
2.  Click on the **Address Bar** at the very top of the window (the bar that shows the folder path).
3.  Delete everything in that bar, type the letters `cmd`, and press **Enter**.
4.  A black window (the Command Prompt) will open, already pointing at your project folder.

### Step 5: Install the Project's "Parts"
In that black window, type this exactly and press **Enter**:
```bash
pip install -r requirements.txt
```
*Wait for it to finish. You will see a lot of bars filling up. When it stops and shows your folder path again, it's done.*

### Step 6: Start the App!
1.  In that same black window, type this and press **Enter**:
    ```bash
    python app.py
    ```
2.  The window will say something like: `* Running on http://127.0.0.1:5000`
3.  **Do not close the black window.**
4.  Open your web browser (Chrome or Edge) and type `http://localhost:5000` into the address bar.
5.  Paste a YouTube link and hit **Analyze**!
