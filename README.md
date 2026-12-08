# Gmail Phishing Analysis Extension

A Chrome/Edge browser extension that connects to Gmail, exports unread Primary inbox messages, and provides an optional Gemini-powered phishing-analysis endpoint.

The extension keeps Gmail credentials and exported email metadata in local files. The popup downloads the unread-email export as `emails.json`.

## Features

- Google OAuth 2.0 authentication with Gmail
- Export of unread messages from the Primary inbox
- Local JSON export with sender, subject, date, and authentication headers
- Account switching and logout
- Windows Chrome native-messaging host that starts the local server
- Optional Gemini API analysis for supplied email text

## Architecture

```text
Chrome extension popup
        |
        | native messaging
        v
Native host (native_host.py)
        |
        v
Flask server (server.py) --> Gmail API
                              |
                              v
                          Gemini API
```

The browser popup communicates with `http://localhost:5000`. The native host registers under `com.email_analysis.server` and starts `server.py` when required.

## Prerequisites

- Windows
- Python 3.10 or newer
- Google Chrome or Microsoft Edge
- A Google account
- A Google Cloud project
- A Gemini API key for the AI analysis endpoint

## Google Cloud Setup

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Enable the **Gmail API**.
3. Configure the OAuth consent screen.
4. Add Gmail read-only scope:

   ```text
   https://www.googleapis.com/auth/gmail.readonly
   ```

5. Create an OAuth 2.0 **Web application** client.
6. Add this authorized redirect URI:

   ```text
   http://localhost:5000/oauth/callback
   ```

7. Download the OAuth client JSON and save it in the project directory as `client_secret.json`.

The JSON must contain a top-level `web` configuration.

## Installation

### 1. Install Python dependencies

From the project directory:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For a Command Prompt session, activate the environment with:

```bat
.venv\Scripts\activate.bat
```

### 2. Configure environment variables

Set a Gemini API key in the terminal used to start the server:

```powershell
$env:GEMINI_API_KEY="your-gemini-api-key"
```

The Gemini key is optional if you only use Gmail export; it is required for `POST /ai/analyze`.

The OAuth redirect URI can be changed with:

```powershell
$env:GOOGLE_REDIRECT_URI="http://localhost:5000/oauth/callback"
```

The value must match the authorized redirect URI in Google Cloud.

### 3. Load the browser extension

1. Open `chrome://extensions` or `edge://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select this project directory.
5. Copy the extension ID shown by the browser.

### 4. Register the native host

Run the installer with the extension ID:

```powershell
python install_native_host.py EXTENSION_ID
```

The installer:

- Builds `dist/email-analysis-host.exe`
- Creates `native_host_manifest.json`
- Writes the Python executable path to local app data
- Registers the native host in the Windows registry

The native host is limited to the supplied extension origin.

## Usage

1. Open the extension popup.
2. Click **Export emails**.
3. If Gmail is not authorized, sign in through the tab opened by the extension.
4. Click **Export emails** again.

The unread Primary inbox messages are saved as `emails.json` and downloaded by the browser.

Use **Choose Another Google Account** to clear the current credentials and start a new Gmail login. Use **Logout Gmail** to remove the local credential file.

To run the Flask server without the native host:

```powershell
python server.py
```

The server listens on `http://localhost:5000`.

## API Endpoints

| Endpoint | Method | Description |
| --- | --- | --- |
| `/` | `GET` | Server status |
| `/login` | `GET` | Start Google OAuth authorization |
| `/oauth/callback` | `GET` | OAuth callback |
| `/emails` | `GET` | Fetch unread Primary inbox messages |
| `/ai/analyze` | `GET`, `POST` | Analyze email text with Gemini |
| `/logout` | `GET` | Remove local Gmail credentials |

Example AI request:

```powershell
$body = @{
  sender = "billing@example.com"
  subject = "Urgent account verification"
  text = "Verify your account now to avoid suspension."
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/ai/analyze" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

## Local Files

Generated and private files are ignored by Git:

| File | Purpose |
| --- | --- |
| `client_secret.json` | Google OAuth web-client configuration |
| `gmail_credentials.json` | Authorized Gmail OAuth credentials |
| `emails.json` | Latest unread-email export |
| `ai_analysis_output.json` | Latest Gemini response |
| `.oauth_state.json` | Temporary OAuth state |
| `native_host_manifest.json` | Generated Chrome native-host manifest |

Do not commit `client_secret.json`, `gmail_credentials.json`, or other credential files.

## Privacy and Security

- Gmail metadata is retrieved with read-only access.
- OAuth credentials are stored locally.
- Email text is sent to Gemini only when the AI endpoint is called.
- Keep API keys and OAuth credentials outside source control.
- This project is intended as a local analysis tool, not a hosted public service.

## Troubleshooting

### Native host cannot start

- Confirm that the extension ID passed to `install_native_host.py` is the current loaded-extension ID.
- Confirm that `dist/email-analysis-host.exe` was created.
- Re-run the installer after reloading or reloading the unpacked extension under a new ID.
- Check `%LOCALAPPDATA%\EmailAnalysisTool\native_host.log`.

### Gmail authorization fails

- Confirm `client_secret.json` was downloaded as a **Web application** client.
- Confirm `http://localhost:5000/oauth/callback` is registered as an authorized redirect URI.
- Confirm the Gmail API is enabled for the Google Cloud project.
- For OAuth testing, add the Google account as a test user if the consent screen is in Testing mode.

### Server dependencies fail

Reinstall from the project directory:

```powershell
python -m pip install --upgrade -r requirements.txt
```
