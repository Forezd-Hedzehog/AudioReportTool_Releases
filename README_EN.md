# Audio Report Tool

[Русская версия](README.md)

A Windows x64 application for batch processing FLAC music collections with CUE sheets. Audio Report Tool splits album files into individual tracks, prepares metadata and cover art, performs audio analysis, and creates reports and release description materials.

<p align="center">
  <img src="assets/main-window.webp" alt="Audio Report Tool main window" />
</p>

## Download

Download the application from the [Releases](https://github.com/Forezd-Hedzehog/AudioReportTool_Releases/releases) page.

Release pages contain the corresponding application packages and version-specific notes.

## Features

- Batch processing of album collections with Image CUE, Mixed CUE, and Tracks CUE.
- Splitting album FLAC files into individual tracks.
- Metadata transfer and cover-art embedding in output FLAC tracks.
- Audio analysis: DR, Crest Factor, Integrated LUFS, LRA, True Peak, and Sample Peak.
- PNG reports with waveform, spectrum/frequency response, and spectrogram visualizations.
- Automatic generation of release description text in TXT format with BBCode markup.
- Optional creation of a BitTorrent v1 torrent file.
- Optional image publication through ImageBan.
- Russian, English, and Bulgarian interface localization.
- Light and dark themes and built-in offline help.

## Quick start

1. Download and extract the application archive.
2. Run `AudioReportTool.exe`.
3. Select the source collection folder and a separate destination folder.
4. Click **Start processing** and monitor the album queue and Events panel.

## System requirements

- Windows x64.
- Source albums in FLAC with matching CUE files.
- 16-bit PCM audio only.
- Free disk space for the processed albums and generated reports.

The application is distributed as self-contained software. A separate .NET Runtime installation is not required.

## Source files and processing

Source FLAC and WAV files are not modified or moved.

A CUE file may be prepared and replaced when required. Its previous version is saved alongside it as `.cue.bak`. Existing backup files are never overwritten.

Cover images may also be updated in the source album folder during processing. The original `Cover.png` or `Cover.jpg` may be moved to `Cover.png.bak` or `Cover.jpg.bak`, and the prepared `Cover.jpg` is placed in its place. Existing backup files are never overwritten.

## Network and privacy

The application checks for updates through GitHub when it starts.

ImageBan publication is optional. Saving an ImageBan API key enables automatic upload attempts during subsequent batch processing. A key is not required for local processing or report generation. The application may upload the selected band/logo image, prepared album covers, and full-size PNG reports. The source collection folder name is used as the ImageBan album name, and uploaded image filenames are sent to the service.

Source FLAC, WAV, CUE files, and the application event log are not uploaded through this feature.

After a successful upload, local copies of uploaded prepared covers and the selected band/logo file may be deleted.

PNG reports are not kept on disk by default: they are deleted after the attempt to generate the BBCode description, regardless of ImageBan configuration or upload results. To retain them, enable **Keep PNG reports on disk** in Settings. The generated BBCode may contain external ImageBan image URLs.

## License

The original project code is licensed under the MIT License. Third-party components retain their own licenses. License texts and third-party notices are included with the application distribution.
