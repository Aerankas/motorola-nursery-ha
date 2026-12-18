# Configuration

[Documentation index](../README.md)

## Account setup

1. Open **Settings > Devices & services > Add integration > Motorola Nursery**.
2. Enter the email used in Motorola Nursery, then the six-digit email code.
3. Select your camera and enter its local IP address or hostname.

The integration obtains the camera credentials and checks the local connection.
No packet capture, phone proxy, or manually copied token is needed.

For an existing installation, open the entry's **Reconfigure** menu and choose
account login. This preserves the entry and camera entity. Existing manually
configured entries continue working without account login. The same menu lets
you change the camera address.

Session and camera credentials are stored in Home Assistant's config entry;
the email code is not saved. Protect your HA configuration and backups as you
would other account credentials. Diagnostics omit account and device data.

## Playback and renewal

Video travels locally: TCP port 77 on the camera tunnels its internal RTSP
service on port 6667. Two private loopback listeners feed an on-demand FFmpeg
relay and Home Assistant's native Stream integration. H.264 video is copied;
PCMA audio is converted to AAC. No third-party WebRTC integration is required.

Startup uses saved camera credentials. In the default transport, if a local
video connection fails, an account-connected entry attempts cloud credential
renewal, with a cooldown
between attempts. Each successful session resumption rotates the cloud token;
the replacement is saved in the config entry before fetching devices.
A rejected session starts Home Assistant reauthentication. Sending another
email code always requires submitting the email form. Incoming LAN mode disables
automatic account renewal; credentials can be refreshed manually by account setup.

For optional incoming LAN readings, see [local readings](local-readings.md).
For older entity layouts, see [migration notes](migrations.md).

## Instant live view

Home Assistant connects to a camera when a dashboard first shows it, which takes
several seconds. To keep a monitor ready to watch and listen to at once:

1. Open each camera's entity settings (cog in its more-info dialog) and enable
   **Preload stream**. Home Assistant then keeps the video connection open and
   reconnects after the camera has been off.
2. Show the camera with a card that starts with sound. Home Assistant's camera
   cards start muted. A third-party card such as the
   [Advanced Camera Card](https://github.com/dermotduffy/advanced-camera-card)
   (tested with v8.3.0) can play the stream unmuted:

   ```yaml
   type: custom:advanced-camera-card
   cameras:
     - camera_entity: camera.nursery
       live_provider: ha
   live:
     auto_play: [selected, visible]
     auto_unmute: [selected, visible]
     auto_mute: []
   ```

For several cameras, add one card per camera. Browsers may block unmuted
playback until the page is tapped; the Home Assistant Companion app may not.
Playback stops while the Companion app is in the background.
