# Gemini API Setup (Free)

This guide explains how to get a free Gemini API key from Google AI Studio and use it in Python.

## Step 1: Open Google AI Studio

Visit Google AI Studio and sign in with your Google account.

## Step 2: Open the API Key Page

From the left sidebar, click:

**Get API Key**

This will open the API key management page.

## Step 3: Create an API Key

Click one of the following buttons:

* **Create API Key**
* **Create API Key in New Project**

Google will automatically generate an API key similar to:

```text
AIzaSyDxxxxxxxxxxxxxxxxxxxxxxxx
```

## Step 4: Save Your API Key

⚠️ **Important:** Never share your API key publicly or upload it to GitHub.

Copy the key and store it safely.

## Step 5: Install the Gemini Python Package

```bash
pip install google-generativeai
```

## Step 6: Configure Gemini in Python

```python
import google.generativeai as genai

genai.configure(
    api_key="YOUR_API_KEY_HERE"
)

model = genai.GenerativeModel("gemini-1.5-flash")
```

Example:

```python
import google.generativeai as genai

genai.configure(
    api_key="AIzaSyDxxxxxxxxxxxxxxxx"
)

model = genai.GenerativeModel("gemini-1.5-flash")
```

## Step 7: Test the Setup

Create a file named `test.py`:

```python
import google.generativeai as genai

genai.configure(
    api_key="YOUR_API_KEY"
)

model = genai.GenerativeModel("gemini-1.5-flash")

response = model.generate_content(
    "Say hello"
)

print(response.text)
```

Run the file:

```bash
python test.py
```

Expected output:

```text
Hello there!
```

## Notes

* Keep your API key private.
* Do not upload API keys to GitHub repositories.
* Use environment variables for production applications.
* The free tier is suitable for learning, testing, and personal projects.

---

**Congratulations! 🎉 Your Gemini API setup is complete and ready to use in Python projects.**
