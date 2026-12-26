---
title: Video Streaming Application
description: Upload a short video and stream it back in several resolutions. Java does the transcoding; Node.js handles playback and auth.
date: 2021-10-01
status: Archived
stack: [Java, Spring Boot, Node.js, MongoDB, FFmpeg]
repo: https://github.com/Enforc3rr/VideoStreamingApplication
featured: true
---
<!-- This file is the source of the project page on dev.prateekkumar.online. Edit it here; the site picks up changes once a day. -->

A backend for short videos: upload a clip of up to two minutes and stream it back in several resolutions. YouTube Shorts gave me the idea, with educational and travel videos in mind.

## Architecture

![Java does the CPU-heavy work, Node.js does the I/O](docs/project-architecture.svg)

## How it's built

- A Java and Spring Boot service accepts the upload, checks its length and runs FFmpeg to make 240p, 480p and 1080p versions in parallel threads.
- A Node.js service handles playback, accounts, search and likes. It streams each video in chunks of about 100 KB using HTTP range requests, and the player picks the resolution with a header.
- I split it this way because transcoding is heavy on the CPU, while playback and login are mostly I/O, which Node.js handles well.
- Both services use the same MongoDB database and the same JWT login.
