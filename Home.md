<p align="center">
  <a href="https://getknit.app/"><img src="https://raw.githubusercontent.com/getknit/knit/main/fastlane/metadata/android/en-US/images/featureGraphic.png" alt="Knit: messaging without the network. Phone to phone over Bluetooth and Wi-Fi." width="720"></a>
</p>

<p align="center">
  <b>How Knit works, explained for curious people.</b><br>
  <a href="https://getknit.app/">Website</a> ·
  <a href="https://getknit.app/docs">User docs</a> ·
  <a href="https://github.com/getknit/knit/releases">Releases</a> ·
  <a href="https://github.com/getknit/knit/issues">Issues</a>
</p>

---

Knit is a messenger for Android that works with no mobile signal, Wi-Fi network or server. Phones pass messages to each other over Bluetooth and Wi-Fi, and they carry messages for people who aren't in range yet.

This wiki explains the mechanisms behind that. It sits between the [website's docs](https://getknit.app/docs), which describe what you'll see in the app, and the [design docs in the repository](https://github.com/getknit/knit/tree/main/docs), which are written for the people building it. You don't need to read code to follow it, but it assumes you know what Bluetooth and Wi-Fi are.

## Guides

| | Guide | What you'll learn |
| :---: | --- | --- |
| 📡 | **[How a message crosses the mesh](How-a-message-crosses-the-mesh)** | How phones flood a message to everyone in range, carry it for hours, and work out what each other is missing when they meet. |
| 📶 | **[The radios Knit uses](The-radios-Knit-uses)** | Bluetooth, Wi-Fi Aware, Wi-Fi Direct, LoRa, relays and direct links side by side: reach, speed, what each carries and how Knit picks one. |
| 🖼️ | **[How pictures and files cross the mesh](How-pictures-and-files-cross-the-mesh)** | Why your words arrive before your photo, how a phone finds someone holding the picture, and what Knit strips before sending. |
| 📲 | **[How a direct file send works](How-a-direct-file-send-works)** | How sending a file of up to 8 GiB straight to a nearby phone differs from an attachment, and how Knit protects it on the way. |
| 🛰️ | **[LoRa and Meshtastic](LoRa-and-Meshtastic)** | What Knit sends through a paired Meshtastic or MeshCore board, how it shares the air, and what a listener on the band can see. |
| 🔗 | **[How direct links work](How-direct-links-work)** | When Knit links your phone straight to a contact's over the Internet or a shared Wi-Fi, how the two phones find each other, what crosses the link and what it reveals. |
| 🌐 | **[What an Internet relay can see](What-an-Internet-relay-can-see)** | How relays carry conversations between people far apart, what they store, and what they can and can't learn. |
| 🔒 | **[Encrypted links between phones](Encrypted-links-between-phones)** | How two phones encrypt the Bluetooth or Wi-Fi Aware link between them, what that hides from radios nearby, and what stays visible. In alpha. |
| 🏷️ | **[Rotating tags in the Bluetooth advert](Rotating-tags-in-the-Bluetooth-advert)** | How your phone's Bluetooth advert swaps your Knit ID for a tag that changes every 15 minutes, how your contacts still recognize you, and what stays visible. |
| 🔢 | **[How Knit numbers its releases](How-Knit-numbers-its-releases)** | How Knit derives its Android versionCode from the version name, and why a hotfix never outranks the next release's alphas. |
| 🐞 | **[Debugging Knit with logs](Debugging-Knit-with-logs)** | How to capture a crash report, a field log, adb logs and a Bluetooth snoop log, what each one reveals about you, and how to read them. |

Start with the first guide: the others build on it. Each one notes the Knit version it was checked against, because the app changes faster than a wiki.

## Other places to read

| If you want to | Go to |
| --- | --- |
| Learn what Knit does and get the app | [getknit.app](https://getknit.app/) |
| Read how a feature behaves from the user's side | [Knit docs](https://getknit.app/docs): [store-and-forward](https://getknit.app/docs/store-and-forward), [radios](https://getknit.app/docs/bluetooth-and-wifi-aware), [encryption](https://getknit.app/docs/encryption), [calls](https://getknit.app/docs/voice-calls) |
| Read the full technical design | [`docs/ARCHITECTURE.md`](https://github.com/getknit/knit/blob/main/docs/ARCHITECTURE.md) and the rest of [`docs/`](https://github.com/getknit/knit/tree/main/docs) |
| See what changed in each version | [Releases](https://github.com/getknit/knit/releases) and [updates](https://getknit.app/updates/) |
| Report something wrong or out of date | [Issues](https://github.com/getknit/knit/issues) |
