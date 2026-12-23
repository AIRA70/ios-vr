# Third-party notices

| Component | Used for | Licence |
|---|---|---|
| [WebXR generic hand](https://github.com/immersive-web/webxr-input-profiles) | Hand model, smoothed for this app | [MIT](licenses/webxr-hand.txt) |
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | Hand tracking | [Apache 2.0](licenses/mediapipe.txt) |
| [OpenVR](https://github.com/ValveSoftware/openvr) | SteamVR driver | [BSD 3-Clause](licenses/openvr.txt) |
| NVIDIA Video Codec header | Video encoding | [MIT](licenses/nvenc.txt) |
| [FFmpeg](https://ffmpeg.org) | Backup video encoder in the PC app | [GPL v3](licenses/ffmpeg-gpl3.txt) |

## FFmpeg source

The PC app includes an unmodified `ffmpeg.exe`, run as a separate program. It is version `N-130566-g43ba638651-20261222`, the `win64-gpl` build by BtbN.

- FFmpeg source: https://github.com/FFmpeg/FFmpeg/tree/43ba638651
- Build scripts, with the sources of the libraries inside it: https://github.com/BtbN/FFmpeg-Builds
