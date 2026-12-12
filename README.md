# ![OnAirTap Banner](media/banner.png)

OnAirTap is a tool for mixed reality capture and/or avatars in some VR games.
It works on both Windows and Linux.

The spectator camera's rendered view is exported via Spout2 texture sharing, for external composition in OBS.

Camera positions are read through shared memory from one of a few supported senders.
 - [VRnyan](https://github.com/LumKitty/VRnyan) by LumKitty, for VTubers using VNyan
 - [OAT-OpenVR-Cam](https://github.com/milkydelta/OAT-OpenVR-Cam), for physical cameras tracked via SteamVR
 - [OAT-StaticCam](https://github.com/milkydelta/OAT-StaticCam), for static physical cameras

### For information on Configuration and Compositing, see the [OnAirTap Wiki](https://github.com/milkydelta/OnAirTap/wiki)


The source code for this project is split across two repositories

 - [This one](https://github.com/milkydelta/OnAirTap)
 - [and this one](https://github.com/milkydelta/OAT.KlakSpout.Runtime)
