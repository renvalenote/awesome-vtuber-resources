# Awesome VTuber Resources

**English** · [日本語](README.ja.md)

A curated guide to tools, tutorials, discovery services, and creator resources for VTubing. Find a starting point for making a model, bringing it to life, going live, or finding the people behind the work.

## Start here

- **Making a model?** Begin with [model creation](#model-creation), then follow the [learning resources](#learning-resources).
- **Ready to stream?** Choose a compatible app from [tracking and streaming](#tracking-and-streaming).
- **Looking for a creator or an asset?** Browse [commissions, assets, and usage rights](#commissions-assets-and-usage-rights).
- **Exploring VTubers and their work?** See [discovery and public credits](#discovery-and-public-credits).
- **Building an integration?** Head to [developer resources](#developer-resources).

Language notes describe the linked website or documentation, not a guarantee of every application's interface language. Check the official source for current compatibility, pricing, and terms.

## Contents

- [Model creation](#model-creation)
- [Tracking and streaming](#tracking-and-streaming)
- [Learning resources](#learning-resources)
- [Commissions, assets, and usage rights](#commissions-assets-and-usage-rights)
- [Discovery and public credits](#discovery-and-public-credits)
- [Developer resources](#developer-resources)
- [Selection and contributions](#selection-and-contributions)

## Model creation

- [Live2D Cubism](https://www.live2d.com/en/) — Create and animate 2D models from illustrations. A starting point for artists and Live2D riggers. **Website: EN / JA.**
- [VRoid Studio](https://vroid.com/en/studio) — Create humanoid 3D characters and export VRM models for compatible applications. **Website: EN / JA.**
- [Inochi Creator](https://github.com/Inochi2D/inochi-creator) — Rig layered 2D artwork for the Inochi2D puppet format, for VTubing and other real-time applications. The source code uses the [BSD-2-Clause license](https://github.com/Inochi2D/inochi-creator/blob/v0_8/LICENSE); the repository notes separate restrictions for branding assets. **Repository: EN.**
- [Ayatsuri2D](https://ayatsuri-2d.org/) — Free, independent 2D rigging editor for Windows, macOS and Linux. Import layered artwork, rig meshes with deformers and weighted bones, and export Cubism-format models and projects. The [export guide](https://ayatsuri-2d.org/docs/export/) documents .moc3 and .cmo3 export; verify project compatibility in Cubism Editor. [Licensing](https://github.com/Ayatsuri2D/ayatsuri_2d/blob/v0.6.6/LICENSING.md): GPL-3.0 editor, MIT runtime and format/import crates, Apache-2.0 C ABI; third-party artwork has separate rights. **Website and repository: EN.**
- [Krita](https://krita.org/en/features/) — Prepare separated, layered artwork for 2D model production and export PSD files. Check the [PSD format limits](https://docs.krita.org/en/general_concepts/file_formats/file_psd.html) and test imports in your rigging tool; Krita is not among Live2D's [confirmed-compatible drawing applications](https://docs.live2d.com/en/cubism-editor-manual/precautions-for-psd-data/). **Website: EN / JA; linked compatibility documentation: EN.**
- [Blender](https://github.com/blender/blender) — Free, open-source 3D creation suite for modeling, rigging, and animating custom avatars. For VRM import/export, use the separately listed VRM Add-on for Blender and follow its version-specific installation instructions. Blender as a whole uses GNU GPL v3; individual files may use compatible licenses. **Official repository: EN.**
- [VRM Add-on for Blender](https://github.com/saturday06/VRM-Addon-for-Blender) — Import, edit, and export VRM avatars in Blender, including humanoid and MToon settings. Follow the installation instructions for your Blender version. **Repository: EN / JA.**

- [Ucupaint](https://extensions.blender.org/add-ons/ucupaint/) — Paint and organize avatar texture layers and masks in Blender, then bake channel images for export. The Blender Extensions build requires Blender 4.2 or newer and uses GPL-3.0-or-later; choose a compatible release for older Blender versions. **Extension page and documentation: EN.**

- [Unity Asset Exporter](https://extractunitypackage.com/unitypackage-to-vrm) — Independent browser tool for converting humanoid avatars in .unitypackage files to VRM 1.0 without installing Unity. The creator documents local package processing, free single-file downloads, and limited free bulk ZIP exports with an optional paid Pro unlock. Output uses PBR materials rather than MToon; VRChat physics are not converted. Check the model's conversion and usage permissions and test the result in your target app. **Website and guides: EN.**

- [Riggle](https://riggle3d.com/) — Browser service that turns a humanoid .glb, .fbx or .vrm model (rigged or not) or a PNG/JPG character picture into a VRM 1.0 avatar with lip-sync visemes, blinking and emotion expressions. You can watch a preview of the expressions before downloading. The free plan covers one finished VRM download per month from an existing 3D model. [Generating a 3D model from an image](https://riggle3d.com/en/guides/ai-image-to-vrm-avatar/) requires paid tokens, and the VRM download is charged separately. A paid REST API is available. Output is VRM 1.0 only, so check that your tracking app supports it (VSeeFace reads VRM 0.x). Check your upload and modification permissions before converting; Riggle [stores uploaded models and images](https://app.riggle3d.com/legal/privacy/). **Website and guides: EN / JA / KO.**
- [Tanglement Free Hair Cards](https://tanglement.ai/free-hair-cards/) — Free 2048 px hair card atlas (six PNG maps) and a finished shoulder-length wavy haircut as a .blend file, for building avatar hair. Commercial use in games and finished avatars is allowed; standalone redistribution or resale of the atlas or haircut is prohibited. The same page offers a paid add-on. **Website: EN.**

- [Doodraw PNGtuber Maker](https://doodraw.com/pngtuber-maker/) — Free browser tool for making a simple PNGTuber avatar. Draw, type, or drop a PNG, JPG, or WebP picture for the idle (mouth closed), talking (mouth open), and optional blink states; the lines get a looping hand-drawn wiggle. Preview the mouth with a hold-to-talk button or your microphone, then download transparent APNG or GIF files for veadotube mini, or a sprite sheet for PNGTuber Plus. No account or watermark; images stay on your device. Made by the team behind the Doodraw drawing app, which is a separate product with paid features. **Website: EN.**

## Tracking and streaming

Match your model format and tracking hardware to the application's requirements before building your setup.

- [VTube Studio](https://denchisoft.com/) — Animate Live2D models with face tracking and control expressions, props, and scene interactions. Its [official documentation and API repository](https://github.com/DenchiSoft/VTubeStudio) also supports plugin development; the repository is not the application's source code. **Website: EN.**
  - [ARVTubeLink](https://github.com/Kalyn-Voris/ARVTubeLink) — Third-party app that sends facial expressions and head pose to desktop VTube Studio over the same local network. Requires Android 12+ or HarmonyOS 3.x+, a device with Huawei AR Engine face tracking, and the VTube Studio plugin API enabled. The [license](https://github.com/Kalyn-Voris/ARVTubeLink/blob/main/LICENSE-ADDITIONAL.md) permits individuals to monetize their own avatar content; company commercial use requires separate permission. **Repository and setup guide: ZH.**
- [VSeeFace](https://www.vseeface.icu/) — Drive VRM 0 avatars with face tracking on 64-bit Windows and exchange tracking data through VMC. VRM 1.0 is not supported; optional hand tracking requires a Leap Motion device. **Website: EN.**
- [VIDX3D](https://booth.pm/en/items/9190545) — Virtual Index’s free webcam tracker for VRM 0.x and 1.0 avatars. Open the downloaded HTML file in Chrome or Edge on Windows or macOS and add it to OBS as a Browser Source. Adjust the avatar’s display delay to match audio delayed by a voice changer. Commercial use is allowed; modification and redistribution are prohibited. **Listing: EN / JA.**
- [Warudo](https://www.warudo.app/) — Build 3D VTuber scenes with avatars, environments, props, and configurable interactions. See the [official handbook](https://docs.warudo.app/docs) for setup and supported tracking systems. **Handbook: EN / JA.**
- [veadotube mini](https://veado.tube/) — Build a PNGTuber avatar from images that react to microphone input, with blinking and switchable expression states. See the [official usage guide](https://veado.tube/docs/usage/mini/) and [OBS capture guide](https://veado.tube/docs/usage/obs/). **Website and documentation: EN.**
- [nizima LIVE](https://nizimalive.com/en/) — Live2D Inc.'s tracking app for animating Live2D models with a webcam or the companion iPhone tracker, with parameter adjustments and collaboration features. This is separate from the nizima marketplace. **Website: EN / JA.**
- [Cursor for Live2D](https://store.steampowered.com/app/4956950/Cursor_for_Live2D/) — Bluebearry Studio’s paid app for 64-bit Windows 10/11. Add a mouse-following Live2D model to a drawing stream or tutorial; Background Mode keeps it off the working desktop while OBS Window Capture can show it with transparency. The [official manual](https://bluebearrywork.github.io/Cursor-for-Live2D-Manual/?lang=en) includes editable `.cmo3`, `.can3`, and PSD examples. Test your model and capture setup before streaming. **Product page: EN / JA; manual: EN / JA / ZH.**
- [OBS Studio](https://obsproject.com/) — Combine an avatar app's video with game capture, audio, and overlays for live streaming or recording. Follow your avatar app's capture instructions, such as the [VTube Studio guide](https://github.com/DenchiSoft/VTubeStudio/wiki/Recording-Streaming-with-OBS). **Website: EN / JA and other languages; linked guide: EN.**
- [LocalVocal](https://github.com/royshil/obs-localvocal) — Roy Shilkrot's OBS plugin for local Whisper speech transcription, with captions displayed through text sources or saved as TXT/SRT. Windows, macOS, and Linux [builds are available](https://github.com/royshil/obs-localvocal/releases); choose one for your setup and test caption accuracy and latency before streaming. Code uses GPL-2.0-or-later; check each model's license separately. Optional cloud translation sends text to the selected provider. **Repository and release notes: EN.**
- [OneComme (わんコメ)](https://onecomme.com/) — Collect chat from multiple streaming platforms, read comments aloud, display comment overlays, and manage viewer participation queues. See the [official documentation](https://onecomme.com/docs/about/) and [terms](https://onecomme.com/terms/): free-version use generally requires attribution, with exceptions; some features and templates are paid. **Linked website and documentation: JA.**
- [VNyan](https://suvidriel.itch.io/vnyan) — Use VRM, VRM 1.0, and VSFAvatar models in a Windows VTubing app, with a node-graph interface for viewer interactions and OBS event integration. **Product page: EN.**
- [VDO.Ninja](https://vdo.ninja/) — Bring remote collaborators' video and audio into OBS. For VTuber avatar feeds, the project's optional Windows [Game Capture companion](https://github.com/steveseguin/game-capture/blob/main/docs/windows-guide.md) can send Spout2 output from apps such as VTube Studio or VSeeFace through VDO.Ninja. For [transparent playback in OBS Browser Source](https://steveseguin.github.io/game-capture/transparency-guide/), enable H.264 browser alpha in Windows Game Capture 0.2.68+, use a transparent Spout2 feed and a VDO.Ninja v31.5+ viewer. The OBS plugin is optional for this path. **Website and documentation: EN.**
- [Stream Gear Mixer](https://booth.pm/ja/items/8177399) — NoroStudio’s free Windows mixer for karaoke streams. Rehearse fader moves and effect switches once, then replay them when the same backing track is recognized. Set separate headphone and stream mixes, and send the stream mix to OBS. Test track recognition and routing before going live. **Listing: JA (partial EN).**
- [Streamer.bot](https://streamer.bot/) — Turn chat and platform events into avatar and scene actions. Its [VTube Studio integration](https://docs.streamer.bot/guide/integrations/vtube-studio) supports model, expression, and hotkey actions alongside OBS controls. The app targets Windows; [macOS and Linux setup](https://docs.streamer.bot/get-started/installation) is experimental. **Website and documentation: EN.**

- [OBS Spout2 Plugin](https://github.com/Off-World-Live/obs-spout2-plugin) — Capture transparent avatar video from VTube Studio or VSeeFace in OBS without capturing the app's settings UI. This 64-bit Windows plugin requires a release compatible with your OBS version. Follow the [VTube Studio capture guide](https://github.com/DenchiSoft/VTubeStudio/wiki/Recording-Streaming-with-OBS) or [VSeeFace guide](https://www.vseeface.icu/spout) for app-specific settings. **Repository and guides: EN.**

- [Inochi Session](https://github.com/Inochi2D/inochi-session) — Animate and stream Inochi2D puppets made in Inochi Creator. The [official download page](https://inochi2d.com/download/) offers free Windows, macOS, and Linux builds; the repository warns that it is still under heavy development and not production-ready. **Repository and download page: EN.**
- [VBridger](https://store.steampowered.com/app/1898830/VBridger/?l=english) — Paid Windows app for tuning face-tracking inputs for VTube Studio or compatible VRM setups. Advanced expressions require appropriate model rigging; creating custom outputs requires the Editor DLC. VMC output carries facial data, not head/eye rotation or body motion. See the [official setup guide](https://github.com/PiPuProductions/VBridger-Documentation/wiki/1.-Getting-Started). **Linked product page and guide: EN.**

- [SlimeVR](https://slimevr.dev/) — IMU-based full-body tracking for 3D VTubing, with open-source server software. Its [compatibility guide](https://docs.slimevr.dev/misc/compatibility.html#vtubing-and-motion-capture) lists VNyan and Warudo support via VMC. Requires separately obtained compatible trackers, either prebuilt or DIY. **Website and guide: EN.**
- [VRM Posing Desktop](https://store.steampowered.com/app/1895630/VRM_Posing_Desktop/) — ACHIOKI's paid posing tool for preparing avatar thumbnails, transparent images, and short MP4 clips. Supports VRM 1.0, VRM Animation (.vrma), and FBX/GLB props. This is a posing and content-production tool, not a model-rigging editor. **Linked product page: EN.**

- [VMagicMirror](https://malaybaku.github.io/VMagicMirror/en/) — Move a VRM avatar with keyboard, mouse, or controller input for work and game streams on 64-bit Windows, without requiring VR hardware. Microphone lip sync and optional webcam head tracking are also available. The [free Standard edition](https://malaybaku.github.io/VMagicMirror/en/download/) has restrictions on some hand-tracking, VMC, and Buddy features; a paid Full edition is available. **Website and documentation: EN / JA.**

- [iFacialMocap](https://www.ifacialmocap.com/) — Send facial tracking from a Face ID-equipped iPhone to compatible avatar apps. The [VSeeFace setup](https://www.vseeface.icu/) requires an avatar prepared with ARKit blendshapes and a shared network for phone and PC. The [iOS editions](https://www.ifacialmocap.com/download/) include a paid ad-free app and a free ad-supported app. **Website: EN / JA; linked VSeeFace guide: EN.**

- [StreamElements Alerts & Overlays](https://streamelements.com/features/overlays) — Create customizable stream alerts and overlays, such as Twitch follower and subscriber notifications. Add them to OBS as a Browser Source using the [official setup guide](https://docs.streamelements.com/selive/guides/overlays-and-alerts); keep the overlay URL private. Core alerts and overlays are free. **Website and guide: EN.**
- [OverlayCast Emoji Rain](https://overlaycast.com/create/emoji-rain) — OBS Browser Source that turns emotes from YouTube Live, Twitch, or Kick chat into effects on the stream or a VTube Studio model. The model mode requires OBS and VTube Studio on the same computer and one-time authorization in VTube Studio. Free preview; live overlay use requires Pro. **Website: EN / JA / KO / TH.**

- [PNGTuber Plus](https://kaiakairos.itch.io/pngtuber-plus) — Build layered PNG avatars with independently moving sprites, attachment, drag, bounce, and speaking/blinking visibility controls for OBS capture. Windows, macOS, and Linux builds are available; the [source project](https://github.com/kaiakairos/PNGTuber-Plus) uses the Unlicense. The author [notes performance problems](https://itch.io/t/4479727/whats-with-this-cpu-usage) on some hardware, so test your streaming setup before use. **Product page and repository: EN.**
- [VRM Live Viewer](https://fantom1x.booth.pm/items/1783082) — Fantom's free Windows 10/11 (x64) viewer for staging VRM avatar dance videos with VMD/BVH motions and customizable backgrounds. VRM 1.0 is not supported. The [official FAQ](https://note.com/fantom1x/n/nb7c0299faa74) permits commercial use of the app, but model, motion, music, and preset-asset permissions must be checked separately. **Product page: JA / partial EN; FAQ: mainly JA.**
- [SAMMI VTube Studio Extension](https://github.com/HueVirtualCreature/SAMMIVtubeStudioExtension) — HueVirtualCreature's MIT-licensed community extension for triggering VTube Studio expressions, model/item actions, and hotkeys from SAMMI automations. Requires VTube Studio 1.21.5 or newer, a running SAMMI Bridge, and authorization inside VTube Studio. [SAMMI Core](https://sammi.solutions/docs/download) officially supports Windows 10 or later; check the extension release's requirements and test buttons before going live. **Repository and documentation: EN.**

- [nizima ACTION!!](https://site.nizima-action.com/en/) — Live2D's browser editor for short avatar videos, with model import, captions, and voice-driven lip sync. Check the desktop [system requirements](https://docs.nizima-action.com/en/manual/system-requirements/); smartphones are unsupported. The beta software is free, including commercial use, under its [terms](https://site.nizima-action.com/ja/terms-of-use/). Provided assets have [separate conditions](https://site.nizima-action.com/ja/material-data-terms-of-use/), including an inquiry requirement for corporate commercial use. **Website and documentation: EN / JA; Japanese terms are authoritative.**

- [Webcam Motion Capture](https://webcammotioncapture.info/) — Animate VRM avatars with webcam-based hand, finger, face, and upper-body tracking on Windows 10+ or macOS Catalina+. Its [setup guide](https://webcammotioncapture.info/manual.php) also covers sending hand tracking to apps such as VSeeFace via VMC. Tracking is free to try; hiding the UI, VMC output, and FBX export require paid access (subscription or prepaid plan). Check the required finger bones and camera-sharing setup before streaming. **Website and documentation: EN / JA.**

- [Shoost](https://www.patreon.com/MuRo_CG/posts/introducing-62585593) — MuRo's Windows compositing tool for adding glow, rim lighting, and background-matched colors to avatar footage. Spout input/output connects apps such as VSeeFace to OBS; OBS needs the Spout plugin. The beta is distributed to paid supporters. The creator permits monetized videos and streams; check imported model, image, and music permissions separately. **Feature guide: EN; [Japanese guide](https://muro.fanbox.cc/posts/3419623): JA.**

- [Wheel of Item](https://wheelofitem.com/vtube-studio-wheel.html) — Add a spin wheel to OBS as a Browser Source. With VTube Studio connected, each result can trigger a different hotkey for an expression, pose, or prop. The basic web wheel is free; per-result VTube Studio hotkeys require Pro. **Setup guide: EN / JA.**
- [V Motion Maker](https://booth.pm/en/items/9294262) — Paid motion editor that runs locally in Chrome or Edge on Windows. Customize presets or build motions on a timeline, check which parameters your Live2D model supports, and export `.motion3.json` for VTube Studio hotkeys. The seller permits use on your own model in monetized streams and videos, but prohibits distributing standalone motion exports. **Listing and bundled guides: EN / JA.**
- [GifSizer](https://gifsizer.com/twitch-emote-resizer) — Free browser tool for resizing and compressing emotes, badges, and banners. The Twitch preset exports 112, 56, and 28 px GIFs and warns about animations over 60 frames; YouTube membership badges export as static PNGs. **Website: EN.**
- [Stream Week Atlas](https://etorchard-csv.activecherry16.chatgpt.site/stream-week/) — Create weekly stream schedules with viewer-local dates and start times. The free browser editor exports watermark-free 1080×1350 portrait PNGs for one city at a time, with up to 14 starts per week across pages. The creator permits monetized channel use of the finished schedules; use authorized images and text. Stream titles are not automatically translated. **Interface: EN / JA / ZH (Traditional).**

## Learning resources

- [Live2D Cubism Tutorials](https://docs.live2d.com/en/cubism-editor-tutorials/top/) — Follow the official model-making workflow, from preparing illustrations to expressions, body movement, and animation. **Documentation: EN / JA.**
- [VRM Documentation](https://vrm.dev/en/) — Learn the VRM avatar format, its ecosystem, and the distinctions between format versions and model usage permissions. **Documentation: EN / JA; some English-path pages remain Japanese.**
- [OBS Studio Quick Start Guide](https://obsproject.com/kb/quick-start-guide) — Follow the official first-stream workflow: automatic configuration, scene sources, audio setup, and a test recording before going live. **Guide: EN.**

- [VRoid Studio Official Tutorials & Help](https://vroid.pixiv.help/hc/en-us/categories/900000339606) — Pixiv's beginner walkthrough and illustrated guides for the stable version of VRoid Studio: create characters, customize hair, import outfit textures, and export VRM models. Check the destination app's VRM-version support before exporting. **Guides: EN / JA.**

- [OBS Compressor and Ducking Guide](https://obsproject.com/kb/compressor-filter) — Learn to reduce loud microphone peaks and lower game or background-music volume while speaking, using OBS's built-in compressor. The official guide explains the controls and provides starting settings for sidechain ducking; tune them for your own audio. **Guide: EN.**

- [OBS Multiple Audio Track Recording Guide](https://obsproject.com/kb/multiple-audio-track-recording-guide) — Record microphone, game, and background-music sources on separate tracks so their levels can be adjusted when editing stream highlights. Keep a combined mix on track 1 for ordinary video-player playback, and enable the required recording tracks in OBS output settings. **Guide: EN.**
- [Twitch AutoMod Guide](https://help.twitch.tv/s/article/how-to-use-automod?language=en_US) — Set up held-message review and blocked/permitted terms for Twitch chat. Private blocked terms are hidden from moderators, which can help protect personal information. AutoMod holds messages for review; it does not automatically timeout or ban users. Language coverage varies by moderation category. **Linked guide: EN.**

## Commissions, assets, and usage rights

A listing is a place to start your own checks. Confirm commercial use, attribution, modification, exclusivity, and redistribution terms with the relevant creator or rights holder. Inclusion here does not endorse every seller or asset on a platform.

- [VGen](https://www.vgen.co/) — Find creators offering model art, rigging, stream graphics, and other commission services. Review each creator's portfolio, deliverables, and terms. **Website: EN.**
- [nizima](https://nizima.com/) — Browse Live2D models and illustrations through Live2D's marketplace. Check the conditions attached to each work. **Website: JA.**
- [VRoid Hub](https://hub.vroid.com/en) — Browse 3D characters and their usage conditions. A public model page does not necessarily permit downloads, streaming, or redistribution. **Website: EN / JA.**
- [Shapeweld Free VRM Models](https://shapeweld.com/free-vrm-models) — Download 415 VRM 0.x avatars: 300 low-poly Polygonal Mind 100 Avatars (CC0) and 115 realistic Microsoft Rocketbox humans (MIT). Round 1 has no face expressions, so it will not lip sync; rounds 2 and 3 and Rocketbox do. No account needed. Check the license shown on each model page. **Website: EN / JA and 8 other languages.**
- [Live2D Sample Models](https://www.live2d.com/en/learn/sample/) — Study official sample models and their construction. Read the applicable sample-data terms before using them in your own work. **Website: EN / JA.**
- [hololive Production Derivative Works Guidelines](https://hololivepro.com/en/terms/) — Consult the rights holder's rules when making relevant hololive fan works. These guidelines do not grant permission for unrelated creators' work. **Guidelines: EN / JA.**
- [BOOTH](https://booth.pm/en) — Browse creator shops for 3D models, textures, and stream assets. Check each item's format, supported applications, and creator-defined usage terms before buying or using it. **Website: EN / JA; listing languages vary.**

- [VN3 License](https://www.vn3.org/) — Free, customizable terms-of-use templates and a [generator](https://www.vn3.org/generator) for distributing avatar and other 3D-model assets. Designed for Japanese law and Japan-based right-holders; permissions depend on each asset's selected terms. **Website: JA; generated terms: Japanese authoritative text, English reference translation, and Korean/Chinese simplified translations.**

- [OKUMONO](https://sozaino.site/) — Find backgrounds, frames, and other graphics for streams and thumbnails. Its [terms](https://sozaino.site/kiyaku) allow free use in monetized streams and modification without credit, but prohibit asset redistribution, selling or publicly distributing stream-screen templates, asset-dominant merchandise sales, and AI training use. **Website: JA; terms also available in EN, Chinese, and Korean.**

- [OpenTracks (formerly DOVA-SYNDROME)](https://opentracks.com/) — Find background music for chat and game streams. The [license](https://opentracks.com/help/articles/license/) permits free commercial background use without attribution, subject to its restrictions and additional creator conditions. Redistributing audio files, streams primarily replaying the provided music, and user Content ID registration are not permitted. **Website and linked terms: JA.**

- [Sound Effect Lab (効果音ラボ)](https://soundeffect-lab.info/) — Find short sound effects for stream segments and edited videos. The [terms](https://soundeffect-lab.info/agreement/) allow free commercial use and modification without credit, subject to restrictions. Redistribution, including sound collections and asset templates containing the sounds, adult-content use, AI training, and registering music containing these sounds with YouTube Content ID are prohibited. **Website and terms: JA.**

- [DailySounds](https://dailysounds.org/?ref=vtuberres) — Preview sound effects and ambience in the browser (notification sounds, whooshes, funny and meme-style clips, rain) for stream segments and edited videos, then download MP3, WAV or OGG files without an account. The [license](https://dailysounds.org/license) allows free commercial use, including monetized streams, and editing; credit is optional. Reselling or re-uploading the raw files as a sound library and registering them with Content ID are not permitted. Some clips are fan-made, meme-style sounds named after films, games or brands, so check those before commercial use. **Website and license: EN.**

## Discovery and public credits

Use directories to find leads, then check the original profile, announcement, or portfolio. Distinguish character design, illustration, Live2D rigging, 3D modeling, and outfit-specific work; one credit does not imply all of these roles.

- [Holodex](https://holodex.net/) — Discover VTuber streams and videos. The [official frontend repository](https://github.com/HolodexNet/Holodex) provides project context and source code. **Repository: EN.**
- [hololive Official Talent Profiles](https://hololive.hololivepro.com/en/talents/) — Find official profiles and illustrator credits where listed. For example, [Ninomae Ina'nis's profile](https://hololive.hololivepro.com/en/talents/ninomae-inanis/) identifies the illustrator; it is not a complete production-credit list. **Website: EN / JA.**
- [VTuber Zukan](https://vtuberzukan.com/) — Browse a directory with sections for VTubers, creators, and organizations. **Website: JA / EN / ZH; content coverage varies. Maintainer affiliation: this directory is also a project of this list's maintainer.**

## Developer resources

- [UniVRM](https://github.com/vrm-c/UniVRM) — Import and export VRM avatars in Unity using the VRM implementation maintained by the VRM Consortium's GitHub organization. **Documentation: EN / JA.**
- [three-vrm](https://github.com/pixiv/three-vrm) — Load and work with VRM avatars in Three.js-based web applications. **Repository: EN.**
- [VMC Protocol](https://protocol.vmc.info/english.html) — Implement motion and expression data exchange between compatible applications using the published OSC-based protocol. **Specification: EN / JA.**

- [OpenSeeFace](https://github.com/emilianavt/OpenSeeFace) — Build webcam-based avatar tracking integrations using facial landmarks sent over UDP and the included Unity receiver components. This is a tracking library rather than a standalone avatar app. Code and models use BSD-2-Clause; redistributed binary builds also require the included third-party license notices. **Repository and documentation: EN.**

- [pyvts](https://github.com/Genteki/pyvts) — Genteki's MIT-licensed Python library for building VTube Studio plugins, including custom tracking parameters. Follow the [tutorial](https://genteki.github.io/pyvts/toctree2_tutorial.html) for connecting and obtaining authorization in VTube Studio; this is a development library, not a standalone tracking app. **Repository and documentation: EN.**

- [godot-vrm](https://github.com/V-Sekai/godot-vrm) — V-Sekai's Godot addon for importing VRM 0.0/1.0 avatars, exporting VRM 1.0, and MToon rendering in custom avatar applications. The [Asset Library build](https://godotengine.org/asset-library/asset/2031) targets Godot 4.1 or newer. Code uses MIT; sample models have separate licenses. Check the documented feature limitations; VRM Animation (.vrma) is not implemented. **Repository: EN / JA, with some untranslated sections.**
- [uOSC](https://github.com/hecomi/uOSC) — hecomi's MIT-licensed OSC client/server library for Unity. Build avatar-motion integrations using the [official VMC Protocol samples](https://protocol.vmc.info/Sample), which use uOSC to exchange VRM bone and expression data. This is a transport library, not a standalone tracking app or a complete VMC implementation; match the sample's Unity/UniVRM dependencies. **Repository: EN; linked samples: EN / JA.**
- [Digital Human Live Games](https://github.com/sikongrufeng/digital-human-live-games) — Python 3.10+ toolkit that turns Chinese chat commands from a JSON Lines feed into text cards for an OBS text source. Includes an offline replay. Live chat collection requires a separate adapter. **Documentation: EN / ZH.**
- [emote-specs](https://github.com/ImageBranch/emote-specs) — MIT-licensed JavaScript rules and helpers for checking supplied emote and badge metadata and fitting animated GIFs under file-size limits. The rules table distinguishes published and measured limits. **Repository: EN. Maintainer affiliation: maintained by ImageBranch, which also runs a free emote resizer.**

## Selection and contributions

This list favors practical resources with clear ownership, an original source, and a distinct purpose. General-purpose tools belong here when they play a clear role in a VTubing workflow. Official product pages, documentation, and creator-owned pages are preferred over mirrors.

When proposing a resource:

1. Provide its canonical URL and a short explanation of the task it helps with.
2. Use the most relevant category and check for an existing entry. Add documentation links to the existing entry unless they provide a distinct learning resource.
3. Note the language of the page or documentation. Do not assume operating-system support, prices, or licensing from another tool in the same category.
4. For creator credits, cite a public statement from the VTuber, rights holder, or credited creator. Identify the role and model or outfit version when available. Leave unknown roles unspecified.
5. Disclose any relationship to the project, and keep the English and Japanese entries in sync.

Do not submit private-identity information, speculative links between past or alternate personas, leaked or unauthorized model files, or voice-cloning materials made without the speaker's permission. This list does not infer identities from voices, appearance, or social connections.


