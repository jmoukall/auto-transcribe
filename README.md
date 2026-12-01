# Auto Transcribe

Watches a lecture folder, turns the recording into a transcript, and adds that transcript to the matching NotebookLM notebook.

## A lecture drop

A drop is a Notability-style export: a zip, an extracted folder, or a PDF or PowerPoint. The notes file name starts with a 3- or 4-digit course number, such as `510 New Note 09.15.25.pdf`. The recording is a `Recordings` folder, or loose audio sitting next to those notes. The notes file identifies the class. It is not uploaded.

## The transcript

The recordings are combined and transcribed on the machine with Whisper. An Apple Silicon Mac uses the MLX model. Any other machine uses faster-whisper on the CPU. The transcript name comes from the course number and the date in the filename.

## NotebookLM

The signed-in account's notebooks are listed, and the program picks the one whose title starts with that same course number. A title such as `NURS 510` does not match; the title has to begin with `510`. If no notebook matches, or more than one does, a note is written beside the drop and nothing is uploaded.

A copy of the transcript is saved in `Transcripts`, then uploaded as a NotebookLM source. After NotebookLM finishes reading it, the original drop moves to `Done`.

A failed or rate-limited upload leaves a small note and can be tried again. When the Google session has expired, the drop waits until the account is signed in again.
