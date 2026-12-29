# Audio Report Tool

[Русская версия](README.md)

Audio Report Tool is a Windows x64 application that automates the preparation of FLAC/CUE music collections. It checks source data, splits albums into individual tracks, transfers metadata and cover art, analyzes audio, and creates reports and release materials.

<p align="center">
  <img src="assets/main-window.webp" alt="Audio Report Tool main window" />
</p>

## How it works

1. **Find and validate albums.** The application finds CUE files and their associated audio files in the source folder and its subfolders. Three layouts are supported: Image CUE, Mixed CUE, and Tracks CUE.
2. **Prepare CUE files.** The application checks album indexes and verifies that the referenced audio files are present. When needed, it prepares CUE data for splitting, including filling in a missing track performer from the album information. If a source CUE must be changed, its previous version is kept beside it as a backup.
3. **Split into tracks.** A separate FLAC file is created for each composition, with its filename and metadata prepared. Where possible, complete portions of the source FLAC are reused, and only the necessary fragments are re-encoded. The recordings are not mastered or intentionally altered.
4. **Artwork and analysis.** Available cover art is prepared for reports and embedded in the output FLAC files. The application calculates DR, Crest Factor, Integrated LUFS, LRA, True Peak, and Sample Peak, and creates waveform, spectrum, frequency-response, and spectrogram views. Comparison with the source WAV is available in supported scenarios.
5. **Build the output collection.** The original folder structure is preserved in a separate output folder. Each album folder contains individual FLAC tracks and an updated CUE file that points to them.
6. **Prepare release materials.** One TXT **Release description** file with BBCode markup is created for the entire collection. The application can also create a single BitTorrent v1 torrent for the complete output collection.

## What you get

- **Prepared music collection** – individual FLAC tracks, updated CUE files, transferred metadata, and embedded cover art where available.
- **PNG reports** – audio-analysis measurements and graphs. Local report retention can be enabled in Settings.
- **Release description** – album and track information, analysis results, and image links when ImageBan publication is configured. The output folder and filename can be customized; by default, the file is saved in the source collection's root folder.
- **Torrent file** – one optional BitTorrent v1 file for the entire output collection. By default, it is saved next to the output folder.

Source FLAC and WAV files are not modified or moved. CUE files may be updated during preparation; the original version is saved as a backup before replacement. The application does not merge results into an existing output folder or overwrite an existing collection.

## Additional features

- Batch processing with a configurable limit for simultaneous albums.
- Optional image publication through ImageBan. An ImageBan key is not required for local processing or report generation.
- Interface in Russian, English, and Bulgarian, with light and dark themes.
- Built-in offline help with search and F1 access.

## Download

The latest version and previous releases are available on the [Releases](https://github.com/Forezd-Hedzehog/AudioReportTool_Releases/releases) page.

## Compatibility

- Windows x64.
- FLAC albums with matching CUE files.
- 16-bit PCM audio. 24-bit and 32-bit PCM are not supported.

The application is distributed as a self-contained package; a separate .NET Runtime installation is not required.

## License

Original project code is released under the [MIT License](LICENSE). Third-party components retain their own licenses; license texts and notices are included with the application distribution.
