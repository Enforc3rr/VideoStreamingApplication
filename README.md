![Logo](Logo.JPG)

# VideoStreamingApplication

A backend for short videos. Users upload a clip of up to 120 seconds and watch it back in several resolutions. YouTube Shorts gave me the idea, but this one is aimed at educational and travel content. [Fireship](https://www.youtube.com/channel/UCsBjURrPoezykLs9EqgamOA) is a good example of how an educational video doesn't need to be long to make its point.

## Tech stack

The server side uses Java and Node.js, each for what it does best:

1. **Java (Spring Boot)** handles uploads and converts videos to different resolutions, because that work is CPU-intensive.
2. **Node.js** handles playback, authentication and authorization, which are mostly simple I/O.

## Updates

- Added Redis to verify where a JWT comes from: the logged-in user's IP address is stored in Redis and compared on later requests.

## Architecture

![System design](Architecture1.jpg)

## Endpoints
| End Point      |   Port Number | HTTP Method   |           Description                   |  Required User registration |
| :---            | :----:  |    :----:     |          :----:                           | ---:   |
| /video/upload    | 8080 | POST          | To Upload Videos                        |  Yes |
| /video/details    | 8080 | POST          | To associate Detail of Video uploaded  |  Yes |
| /video/thumbnailUpload    | 8080 | POST          | To Upload Thumbnail                        |  Yes |
| /video/delete/:videoID    | 8080 | DELETE          | To Delete Uploaded Videos and thumbnail corresponding to it |  Yes |
| /video/fetch      | 8000 | GET           | To Fetch All Available Videos           | No   |
| /video/thumbnail/:id      | 8000 | GET           | To Fetch thumbnail associated with a video  | No   |
| /video/user/registration|8000 | POST | To register the user |  No |
| /video/user/login|8000 | POST | for User Login returns jwt in response |  No |
| /video/search/:keyword|8000 | GET | For Video Search |  No |
| /video/playback/:id|8000 | GET | For Video Playback |  Yes |
| /video/like/:id|8000 | POST | For Liking The Video |  Yes |
| /video/dislike/:id|8000 | POST | For Dis-Liking The Video |  Yes |

## Models

Fields marked with \* must be unique (user) or come from the upload response (video).

### User registration (request body)

- username\*
- password
- firstName
- lastName
- email\*
- countryOfUser
- role

### Video details (request body)

- fileName\*
- videoLength\*
- titleOfVideo
- captionOfVideo
- uploadTime\*
- genreOfVideo

The upload response includes the marked fields when the video meets the requirements.

### Thumbnail details (request body)

- thumbnailName (same as the name of the video)
- videoID
- thumbnailExtension

## To do

- [x] Authentication and authorization
- [x] Let uploaders delete their own videos
- [x] Likes and dislikes
- [x] JWT origin verification
- [ ] User interface
- [ ] Better exception handling
- [ ] Comments
- [ ] OAuth login
- [ ] A web server with a reverse proxy, such as Nginx

## Known issues

1. Uploaded thumbnails aren't converted to a lower resolution.

## Running it locally

1. Set up a local MongoDB server with a database named `VideoStreamingApplication`.
2. Install a current version of [FFmpeg](https://www.ffmpeg.org/download.html) and update its path in the code.
3. Update the input and output folders for the converted videos.

If you're a front-end developer, read the controller classes to see each request and response.
