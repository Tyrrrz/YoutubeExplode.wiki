## Q: How do I use this library?

A: Check out the [usage examples](https://github.com/Tyrrrz/YoutubeExplode/wiki/Usage-examples)

## Q: Does this work with .NET Core? How about UWP? What about Mono?

A: This library targets .NET Standard 1.1 and supports all corresponding platforms. Use [this table](https://github.com/dotnet/standard/blob/master/docs/versions.md) for reference.

## Q: What's the difference between different adaptive modes?

A: Youtube media streams come in three forms: ones that have both video and audio (mixed, adaptive mode is none), ones that have only video (adaptive mode is video) and ones that have only audio (adaptive mode is audio). When you play a video on Youtube, typically what you get is two media streams playing simultaneously - one for video and one for audio. Adaptive streams offer a much broader range of qualities, but they need a separate tool/library (like ffmpeg) to combine them into one file.

## Q: I'm trying to download a video but it doesn't have sound, what gives?

A: Some media streams have both video and audio, while some only have either of the two. See previous question for a more detailed answer.

## Q: What kind of metadata does YoutubeExplode retrieve?

A: Check out the properties in model classes: [VideoInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/VideoInfo.cs), [UserInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/UserInfo.cs), [PlaylistInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/PlaylistInfo.cs), [MediaStreamInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/MediaStreamInfo.cs), [ClosedCaptionTrackInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/ClosedCaptionTrackInfo.cs) and [others](https://github.com/Tyrrrz/YoutubeExplode/tree/master/YoutubeExplode/Models)