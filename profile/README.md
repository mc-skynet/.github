# SKYNET-NAS

Personal NAS infrastructure and applications.

## Applications for UGOS Pro

| Repository | What it is | Status |
| --- | --- | --- |
| [music-assistant-ugos](https://github.com/mc-skynet/music-assistant-ugos) | [Music Assistant](https://www.music-assistant.io/) packaged for the UGOS Pro App Center (AMD64) | Built and installed on a DXP2800; no public release yet |
| [torrserver-ugos](https://github.com/mc-skynet/torrserver-ugos) | [TorrServer](https://github.com/YouROK/TorrServer) packaged for the UGOS Pro App Center (AMD64) | Built and installed on a DXP2800; no public release yet |
| `hermes-ugos` | [Hermes Agent](https://github.com/NousResearch/hermes-agent) packaged for the UGOS Pro App Center (AMD64) | Developer build, installed on a DXP2800; repository is private |
| `zigbee2mqtt-ugos` | [Zigbee2MQTT](https://www.zigbee2mqtt.io/) with an Eclipse Mosquitto broker for a USB Zigbee coordinator (AMD64) | Built and installed on a DXP2800; kept locally, no repository |
| `gitea-ugos` | [Gitea](https://about.gitea.com/) self-hosted Git service with built-in SSH (AMD64) | Built and installed on a DXP2800; repository is private |
| `wardrowbe-ugos` | [Wardrowbe](https://github.com/Anyesh/wardrowbe) wardrobe manager with AI outfit suggestions, bundled with PostgreSQL and Redis (AMD64) | Package sources and Compose stack tested; a first install failed under UGOS access lists and the fix is in the next build; repository is private |

These are unofficial community packages. They are not affiliated with or endorsed by UGREEN or the upstream projects.

See each public repository for its current status, installation requirements and license.

## Install and update a UGOS package

1. Install Docker from App Center and check the firmware and CPU requirements for the package.
2. Verify the `.upk` against its `SHA256SUMS` file. In App Center, choose **Manual installation** and select the UPK. For a developer build, follow the [UGREEN device authorization guide](https://developer.ugnas.com/doc/backend/quick-start/testing.html) if prompted.
3. Select a dedicated private data folder. Some packages ask for more values at installation, such as a password, a secret or the address of the NAS; each package's README lists them. For Hermes Agent, set a dashboard password and use it to sign in as `admin` when opening the app.
4. Before updating, stop the app and back up the data folder. Install the newer UPK over the current version and select the original folder if prompted.

A new upstream release needs a new UGOS package build before it can be installed through App Center.
