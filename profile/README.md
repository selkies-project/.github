<p align="center">
  <img src="https://raw.githubusercontent.com/selkies-project/selkies/main/docs/assets/logo/horizontal.svg" alt="Selkies" width="340">
</p>

<h3 align="center">Linux desktops and applications in any web browser.</h3>

<p align="center">Part of <a href="https://www.linuxserver.io"><img src="https://raw.githubusercontent.com/selkies-project/.github/main/assets/linuxserver.svg" alt="LinuxServer.io" title="LinuxServer.io" width="182" align="middle"></a></p>

<p align="center">
  <a href="https://selkies.io">selkies.io</a> ·
  <a href="https://docs.selkies.io">Selkies docs</a> ·
  <a href="https://sealskin.app">sealskin.app</a> ·
  <a href="https://docs.sealskin.app">SealSkin docs</a> ·
  <a href="https://discord.gg/wDNGDeSW5F">Discord</a>
</p>

Selkies is an open-source streaming engine that puts a Linux desktop, or a single application, in a browser tab with
low latency. There is nothing to install on the device you use it from. Around it is a family of projects: ready-made
container images for nearly a hundred applications and desktops, and SealSkin, which launches them on demand for you
or your whole team.

![Blender running on a server and streamed to a browser by Selkies](https://raw.githubusercontent.com/selkies-project/selkies/main/docs/assets/screenshot.jpg)

**Hundreds of millions of pulls.** That is the total across the 96 [LinuxServer.io](https://www.linuxserver.io) desktop
and application images now built on Selkies.

## Where to start

| I want to... | Use |
| --- | --- |
| Run a full Linux desktop in my browser | [Webtop](https://github.com/linuxserver/docker-webtop), on Ubuntu, Debian, Fedora, Arch, or Alpine |
| Run one application in my browser | A [LinuxServer.io](https://www.linuxserver.io) image, such as [Firefox](https://github.com/linuxserver/docker-firefox), [Blender](https://github.com/linuxserver/docker-blender), or [Obsidian](https://github.com/linuxserver/docker-obsidian) |
| Launch isolated applications on demand, for one person or many | [SealSkin](https://github.com/selkies-project/sealskin) |
| Put my own application in a browser | The [LinuxServer.io base images](https://github.com/linuxserver/docker-baseimage-selkies) or the [Selkies base container](https://docs.selkies.io/components/base-image) |
| Run GPU desktops on Kubernetes | The [EGL](https://github.com/selkies-project/docker-selkies-egl-desktop) and [GLX](https://github.com/selkies-project/docker-selkies-glx-desktop) desktops |
| Add a desktop to Jupyter, Coder, or Open OnDemand | [`selkies session`](https://docs.selkies.io/platforms) |
| Stream a Linux machine I already have | The [native packages or AppImage](https://docs.selkies.io/native) |

## Try it

With Docker, and no GPU needed:

```bash
docker run --rm -it --name selkies --shm-size=2g -p 8080:8080 \
    -e PASSWD=choose-a-password \
    ghcr.io/selkies-project/selkies/desktop:latest-ubuntu26.04
```

Open <https://localhost:8080>, accept the self-signed certificate, and log in as `ubuntu` with the password you chose.
[Getting Started](https://docs.selkies.io/start) adds Intel, AMD, and NVIDIA GPUs.

## How it fits together

| | Project | What it does |
| --- | --- | --- |
| **Engine** | [Selkies](https://github.com/selkies-project/selkies) | Captures, encodes, and streams the session, and serves the web client. |
| **Images** | [LinuxServer.io base images](https://github.com/linuxserver/docker-baseimage-selkies) | Package Selkies for each distribution. 96 LinuxServer.io images are built on them, [Webtop](https://github.com/linuxserver/docker-webtop) included. |
| **Catalog** | [SealSkin Apps](https://github.com/linuxserver/sealskin-apps) | Describes more than 100 of those applications and desktops for SealSkin to launch. Add one with a pull request. |
| **Platform** | [SealSkin](https://github.com/selkies-project/sealskin) | Starts each application in its own container, on Docker, Kubernetes, or a cluster, and handles sign-in, files, and sharing. |

Stop wherever suits you: use the engine alone, run a single image, or let SealSkin manage everything.

## Selkies, the engine

- **One port, any modern browser.** Chromium, Firefox, and Safari. WebSockets by default, so it works behind an
  ordinary reverse proxy; WebRTC is there when you want it.
- **Hardware encoding where you have it.** H.264, H.265, VP8, VP9, and AV1, with NVENC on NVIDIA and VA-API on Intel
  and AMD where the GPU supports the codec, and software encoding everywhere else.
- **X11 and Wayland**, with zero-copy capture on supported GPU paths.
- **More than a picture.** Sound, microphone, webcam, gamepads, touch, file transfers, and a clipboard for text and
  images.
- **Built for containers.** It needs neither systemd nor a privileged container.

## SealSkin, the platform

**Your browser is your new computer.** SealSkin runs each application in an isolated container on a server you control.
Links, files, and downloads you send to it open there instead of on your device.

- **Use it from anywhere:** the built-in web app, or the clients for
  [Chrome](https://chromewebstore.google.com/detail/sealskin-isolation/lclgfmnljgacfdpmmmjmfpdelndbbfhk),
  [Firefox](https://addons.mozilla.org/en-US/firefox/addon/sealskin-isolation/),
  [iPhone and iPad](https://apps.apple.com/us/app/sealskin/id6758210210), and
  [Android](https://play.google.com/store/apps/details?id=io.linuxserver.sealskin).
- **Keep it or throw it away:** give an application a persistent home, or start clean every time.
- **Share a session:** collaboration rooms have chat, voice, video, and control hand-off, and guests need no account.
- **Fit it to your setup:** OpenID Connect or SAML sign-in, per-session VPN exits, and your own application catalogs.

[Set up a SealSkin server](https://docs.sealskin.app/start)

## More projects

| Project | What it does |
| --- | --- |
| [proot-next](https://github.com/selkies-project/proot-next) | PRoot rewritten in Rust: `chroot`, bind mounts, and a bubblewrap front end, with no privileges. |
| [PRoot Apps](https://github.com/linuxserver/proot-apps) | Installs applications inside a running container, without root. |
| [DesktopMark](https://github.com/selkies-project/desktopmark) | A reproducible benchmark for browser-based desktop streaming. |

pixelflux (video) and pcmflux (audio), the capture and encoding libraries, are now developed in the
[Selkies repository](https://github.com/selkies-project/selkies/tree/main/crates).

## Community

Selkies [began with Google engineers](https://web.archive.org/web/20210310083658/https://cloud.google.com/solutions/gpu-accelerated-streaming-using-webrtc)
and is now developed by academic researchers, LinuxServer.io, and community contributors.

**We need more maintainers and contributors.** Code, testing on hardware we don't have, documentation, translations,
and new catalog applications all help.

- **Ask or chat:** [Discord](https://discord.gg/wDNGDeSW5F) or
  [Discussions](https://github.com/selkies-project/selkies/discussions)
- **Report a bug:** [Selkies](https://github.com/selkies-project/selkies/issues) or
  [SealSkin](https://github.com/selkies-project/sealskin/issues). For a problem with one LinuxServer.io image, use
  that image's repository.
- **Contribute:** [development guide](https://docs.selkies.io/development) and
  [governance](https://github.com/selkies-project/.github/blob/main/GOVERNANCE.md)
- **Report a vulnerability privately:**
  [security policy](https://github.com/selkies-project/.github/blob/main/SECURITY.md)
- **Support the work:** [Open Collective](https://opencollective.com/linuxserver)

Selkies and SealSkin are open source under the [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). Other
repositories, third-party components, and the applications inside the images carry their own licenses.
