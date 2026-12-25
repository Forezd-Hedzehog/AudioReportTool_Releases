# Audio Report Tool

[Русская версия](README.md)

Audio Report Tool is a Windows x64 application for batch processing FLAC music collections with CUE sheets. It splits album files into individual tracks, prepares metadata and cover art, analyzes audio, and creates visual reports and release description materials.

<p align="center">
  <img src="assets/main-window.webp" alt="Audio Report Tool main window" />
</p>

## Features

- Batch processing of Image CUE, Mixed CUE, and Tracks CUE.
- Splitting album FLAC files into individual tracks, with metadata and cover-art transfer.
- Audio analysis: DR, Crest Factor, Integrated LUFS, LRA, True Peak, and Sample Peak.
- PNG reports featuring waveforms, spectrum, frequency response, and spectrograms.
- TXT release descriptions with BBCode, BitTorrent v1 torrent creation, and optional integration with ImageBan, an image hosting service.
- Interface in Russian, English, and Bulgarian; light and dark themes; built-in offline help.

## Download

The latest version and previous releases are available on the [Releases](https://github.com/Forezd-Hedzehog/AudioReportTool_Releases/releases) page.

## Compatibility

Windows x64 · FLAC with CUE · 16-bit PCM. The application is distributed as a self-contained package; a separate .NET Runtime installation is not required.

## Processing notes

Source FLAC and WAV files are not modified. CUE files and cover art in the source folder may be updated; backups are created before replacement.

Updates are checked through GitHub.

## License

The project code is released under the MIT License. Third-party components retain their own licenses; license texts and notices are included with the application distribution.
