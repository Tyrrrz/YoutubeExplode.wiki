## Q: How do I use this library?

A: Check out the [usage examples](https://github.com/Tyrrrz/YoutubeExplode/wiki/Usage-examples)

## Q: Does this work on .NET Core/UWP/Mono/Xamarin?

A: This library targets .NET Standard 1.1 and supports all corresponding platforms. Use [this table](https://github.com/dotnet/standard/blob/master/docs/versions.md) for reference.

## Q: I'm trying to download a video but it doesn't have sound, why does it happen?

A: Some media streams have both video and audio, while some only have either of the two. To determine what's inside of the stream - inspect the `ContentType` property.

## Q: What's the difference between different content types?

A: Youtube media streams come in three forms: ones that have both video and audio (mixed content), ones that have only video (content is video) and ones that have only audio (content is audio). When you play a video on Youtube, typically what actually happens is that your browser is playing two media streams simultaneously - one for video and one for audio. Non-mixed streams offer a much broader range of qualities, but they need a separate tool/library (like [ffmpeg](https://ffmpeg.org/)) to combine them into one file.

[Example of muxing two videos into one using ffmpeg.](https://superuser.com/questions/277642/how-to-merge-audio-and-video-file-in-ffmpeg)

## Q: What kind of metadata does YoutubeExplode retrieve?

A: Check out the properties in model classes: [VideoInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/VideoInfo.cs), [UserInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/UserInfo.cs), [PlaylistInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/PlaylistInfo.cs), [MediaStreamInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/MediaStreamInfo.cs), [ClosedCaptionTrackInfo](https://github.com/Tyrrrz/YoutubeExplode/blob/master/YoutubeExplode/Models/ClosedCaptionTrackInfo.cs) and [others](https://github.com/Tyrrrz/YoutubeExplode/tree/master/YoutubeExplode/Models)