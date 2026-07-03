# Sound Buddy — Downloads

Official download home for **Sound Buddy**, a desktop audio analysis & grading app for macOS.

👉 **[Download the latest version](https://github.com/on-par/sound-buddy-releases/releases/latest)**

## Install

1. Download `Sound.Buddy-<version>-arm64-mac.zip` from the latest release.
2. Unzip it and drag **Sound Buddy.app** to **/Applications**.
3. First launch: right-click the app → **Open** (it's an unsigned build, so macOS
   shows an "unidentified developer" prompt once). Or run:
   ```
   xattr -dr com.apple.quarantine "/Applications/Sound Buddy.app"
   ```

The app is fully self-contained — the audio toolchain (sox, ffmpeg/ffprobe) and a
Python runtime are bundled inside, so there's nothing else to install.

## Requirements

- **Apple Silicon (M1 or newer)** — arm64 only.
- **macOS 26 (Tahoe) or newer.**

---

This repository hosts release binaries only. The application source lives in a private
repository.
