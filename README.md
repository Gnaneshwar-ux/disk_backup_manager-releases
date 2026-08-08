# Disk Backup Manager for Windows

Official executable downloads for Disk Backup Manager.

## Download

**[Download the latest Windows version](https://github.com/Gnaneshwar-ux/disk_backup_manager-releases/releases/latest)**

Download `DiskBackupManager.exe`. Python and installation are not required.

## Getting started

1. Copy the EXE to the disk where you want to keep the application.
2. Double-click `DiskBackupManager.exe`.
3. Connect and unlock the phone or tablet when using USB.
4. Follow the numbered menus. Use `X` to return or exit.

By default, the app proposes a `Media` folder on the drive containing the EXE. You can select a different backup destination before any files are copied.

Windows SmartScreen may warn about a newly downloaded unsigned application. Verify that the download came from this repository and compare its SHA-256 checksum before choosing **Run anyway**.

## Main features

- Back up from Windows disks, removable drives, selected folders, phones, and tablets.
- Select photos, videos, audio/MP3, documents, archives, or other files.
- Choose source folders using file counts, category totals, and sizes.
- Route selected source folders to custom destination folders.
- Skip exact duplicates using SHA-256 content verification.
- Resume interrupted backup, cleanup, and restore sessions.
- Review backup history and search indexed or backed-up filenames.
- Safely clean verified source files individually or in faster batches.
- Restore files to their original paths without silently overwriting different files.

## Safety and privacy

- Backup does not automatically delete source files.
- Cleanup is a separate action and requires verified backup or duplicate proof.
- Changed, missing, and unverifiable files are kept.
- Progress is saved so interrupted operations can resume.
- Indexes, hashes, history, and job state stay locally with the application.
- The application has no telemetry and does not upload file information.

Keep the EXE and its generated `state` folder together. Do not manually remove or edit the `state` folder while the application is running.

## Verify the download

Open PowerShell in the download folder and run:

```powershell
Get-FileHash .\DiskBackupManager.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` attached to the same release.

## Requirements

- Windows 10 or Windows 11.
- A data-capable USB cable for portable devices.
- An unlocked phone or tablet with file-transfer access enabled.
- Enough free space on the selected backup disk.

MTP-connected devices can be slower than mounted disks, and Android app-private folders may not be visible to Windows.

