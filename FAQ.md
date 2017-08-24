## Q: How do I use this library?

A: Check out the [usage examples](https://github.com/Tyrrrz/YoutubeExplode/wiki/Usage-examples)

## Q: Does this work on .NET Core/UWP/Mono/Xamarin?

A: This library targets .NET Standard 1.1 and supports all corresponding platforms. Use [this table](https://github.com/dotnet/standard/blob/master/docs/versions.md) for reference.

## Q: Why are there multiple types of streams: Mixed, Audio and Video?

A: Until some long time ago, Youtube used to deliver content using mixed streams, which contained both audio and video tracks. Nowadays, in order to save bandwidth and offer broader range of qualities, they provide content by playing two separate streams simultaneously, one for audio and one for video. If you want to mix adaptive streams into one file - you can do so by using external tools such as [ffmpeg](https://ffmpeg.org).

- [Here's an example project that uses YoutubeExplode and ffmpeg to download videos from Youtube](https://github.com/Tyrrrz/YoutubeDownloader)
- [Here's an example snippet that uses YoutubeExplode and ffmpeg to download videos from Youtube by SlowLogicBoy](https://gist.github.com/SlowLogicBoy/c6e76e1c4d85cddfe414dd436f5a82d8)

## Q: Are mixed streams limited at 720p quality?

A: Yes, mixed streams only go up to 720p/30fps in quality.