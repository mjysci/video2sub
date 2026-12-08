# video2sub

video2sub is a command-line tool that transcribes video/audio/url to subtitles. It supports various subtitle formats such as txt, srt, vtt, tsv, and json. The tool uses speech recognition models from [faster-whisper](https://github.com/SYSTRAN/faster-whisper) to perform transcription.

## Requirements

Python 3.12+ and ffmpeg are required. **Pixi installs both for you**; for the pipx install you need ffmpeg on your `PATH`.

## Installation

### Install with Pixi (recommended)

Install [Pixi](https://pixi.prefix.dev/latest/installation/), then from the project root activate the environment with cpu only:

```sh
pixi shell
```

Or with gpu support (CUDA libraries are included, no system CUDA/cuDNN needed):

```sh
pixi shell -e cuda
```

Then run `video2sub` from inside the environment as shown in [Usage](#usage).

### Install with pipx (cpu only)

```sh
pipx install video2sub
```

Note: GPU transcription via pipx requires a system CUDA/cuDNN setup, which Pixi handles automatically — prefer the Pixi install for GPU support.

(Optional) Copy `config.vide2sub.example.yml` to `~/.config/` (win `%UserProfile%\.config`) then rename it to `config.video2sub.yml`. Edit it to your prefer default value.

## Usage

```sh
video2sub [video_url] [--lang] [--model] [--proxy] [--output] [--verbose] [--force]
```

|Argument|Description|
|---|---|
|video_url|The URL of the video or path of the video/audio file.|
|--lang|The language code of the audio file to be transcribed. Default: "en".|
|--model|The name/path to the speech recognition model to be used for transcription. Default: "small".|
|--proxy|Proxy to be used for downloading the video from url.|
|--output|Output format: txt, vtt, srt, tsv, json. Default: "txt".|
|--verbose|Show output.|
|--force|Force to retrieve then transcribe video regardless of existing audio or subtitle file.|

Note: If the --lang or --model arguments are not specified, the tool will use the default values which can be set by the user in the configuration file `~/.config/config.video2sub.yml`.

## Examples

1. Transcribe a video from a URL using default config:

    ```sh
    video2sub https://www.youtube.com/watch?v=dQw4w9WgXcQ
    ```

1. Transcribe a video from a English spoken video file using medium model and save it as a .vtt subtitle:

    ```sh
    video2sub my_video.mp4 --lang en --model medium --output vtt
    ```

1. Transcribe an audio file and save it as a .srt subtitle:

    ```sh
    video2sub my_audio.mp3 --output srt
    ```
