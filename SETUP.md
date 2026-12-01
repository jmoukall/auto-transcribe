# Set up Lecture Uploads

You only do this once. After that, drop files into a folder.

## Before you start

1. Your Google account already has notebooks whose titles **start with** the course number, such as `510 Pharmacology`.
2. This folder is on the Mac you are using.

## Steps

1. Open the `auto-transcribe` folder.
2. Double-click `Setup.command`.
   - If Mac says it cannot open it, right-click `Setup.command`, choose Open, then Open again.
3. A Terminal window appears. Press Return when it asks you to continue.
4. A folder named `Lecture Uploads` opens inside `Downloads / nursing`. If `nursing` was not there, Setup creates it. Leave that folder there.
5. When it says **Now login to Google**, a sign-in window opens. Sign in **in that window**, not in Safari. Wait until you see your notebooks. Leave the window open.
6. When it asks whether to start the program when you log in, choose **y**.

## Try it now

In Terminal, from this project folder:

```bash
.venv/bin/auto-transcribe --dry-run "path/to/Note Sep 15, 2026.zip"
```

You should see course number `516` (from the PDF inside) and a transcript name like `516 sep 15 26.txt`. This does not upload anything.

If that looks right:

```bash
.venv/bin/auto-transcribe --once "path/to/Note Sep 15, 2026.zip"
```

Wait for a notification that the transcript was uploaded.

On a new Mac, after Setup finishes, confirm everything in Terminal:

```bash
.venv/bin/auto-transcribe --check
```

To try the hands-off folder, choose **y** for start at login, then drop the zip into `Lecture Uploads`.

## Everyday use

1. Export the lecture from Notability. The PDF inside must start with the course number, such as `516 Note Sep 15, 2026.pdf`.
2. Drop one or more zips **or already-extracted folders** into `Downloads / nursing / Lecture Uploads`.
3. Wait for the notification. The transcript is added to the matching Google notebook. A copy is saved in `Lecture Uploads / Transcripts`. The zip or folder moves to `Lecture Uploads / Done`.

Notability sometimes saves a zip, sometimes a folder, and sometimes two loose files such as `515 Note Oct 24, 2026.pdf` and `Recording 1`. All of those are one lecture. A zip is extracted automatically. A folder is used as-is. A PDF sitting next to a `Recordings` folder or next to a recording file is paired with that audio.

If Recordings has more than one audio file or audio zip, they are combined into one file, transcribed, and that transcript is uploaded. The notebook is chosen only when its title starts with the same course number. The PDF is not uploaded.

The transcript name comes from the course number and the date on the zip or folder. `Note Sep 15, 2026.zip` becomes `516 sep 15 26.txt`. If that name is already used, the next one is `516 sep 15 26 (2).txt`.

You can drop several lectures at once. They are queued and handled one at a time.

## If something is wrong

- `510.needs-notebook.txt` means no notebook title started with that number, or more than one did.
- `510.rate-limited.txt` means Google asked us to wait. Leave the file; it will be tried again later.
- Your Mac must be on and awake while the transcript is being created and uploaded.
- If a browser window never opens during setup, run `Setup.command` again and sign in in the window that opens.
- If setup mentions Full Disk Access, open System Settings → Privacy & Security → Full Disk Access, turn on Terminal, then run Setup again.
- If a notification says Google sign-in expired, double-click Setup, sign in again, then drop the file once more.

## Moving this to another Mac

1. Copy the `auto-transcribe` folder. Do not copy `~/.auto-transcribe` from the old Mac. If Setup says `python: command not found`, delete the `.venv` folder inside `auto-transcribe`, then run Setup again.
2. Double-click `Setup.command` on the new Mac. That installs a fresh copy and opens the Google sign-in window.
3. Run `.venv/bin/auto-transcribe --check` and wait until Google is `OK`.
4. Drop one lecture zip into `Downloads / nursing / Lecture Uploads`.
