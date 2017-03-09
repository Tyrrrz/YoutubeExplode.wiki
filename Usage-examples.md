You can see some typical usage examples on this page. Consider also checking out the [Console](https://github.com/Tyrrrz/YoutubeExplode/tree/master/YoutubeExplodeDemoConsole) and [WPF](https://github.com/Tyrrrz/YoutubeExplode/tree/master/YoutubeExplodeDemoWpf) demos.

## Get video info

Shows how to get basic information on a video by its ID.

````c#
using (var client = new YoutubeClient())
{
    // Get video info
    var videoInfo = await client.GetVideoInfoAsync("video_id_goes_here");

    // Print some of it to console
    Console.WriteLine($"This video is titled <{videoInfo.Title}>");
    Console.WriteLine($"It was uploaded by {videoInfo.Author} and gained {videoInfo.ViewCount} views");
}
````

## Download media stream

Shows how to download a video.

````c#
using (var client = new YoutubeClient())
{
    // Get video info
    var videoInfo = await client.GetVideoInfoAsync("video_id_goes_here");

    // Select a media stream with the highest quality that has both audio and video
    // (adaptive streams have either video or audio, while non-adaptive have both)
    var streamInfo = videoInfo.Streams
             .Where(s => s.HasVideo && s.HasAudio)
             .OrderBy(s => s.Quality)
             .Last();

    // Download it to file
    string fileName = $"{videoInfo.Id}_{streamInfo.Quality}.{streamInfo.FileExtension}";
    using (var input = await client.GetMediaStreamAsync(streamInfo))
    using (var output = File.CreateNew(fileName))
        await input.CopyToAsync(output);
}
````