Knit works phone to phone out of the box, over Bluetooth and Wi-Fi Aware, with hops of tens of metres. Pair a LoRa board with your phone and Knit gets a second kind of hop that can cross kilometres of open ground. Knit works with boards running Meshtastic firmware and, since Knit 2.13.0, boards running MeshCore. The board is optional, and nothing goes out over it until you pair one, set it up and turn LoRa on.

This page covers what Knit sends over each kind of board, how it shares the air, and what a listener on the band can see. It builds on [How a message crosses the mesh](How-a-message-crosses-the-mesh).

*Checked against Knit 2.13.0, the first release with MeshCore support.*

## What LoRa is good at

LoRa is a radio modulation that trades speed for range on very little power. On Meshtastic's default LongFast preset, a full-size packet of about 230 bytes takes around two seconds to send, and a short direct message about one second. MeshCore's default European preset is quicker: a full packet takes a little over a second.

The air is shared, too. Every board in range on the same frequency and settings hears every packet, and only one can transmit at a time without collisions. Some regions also limit by law how much of each hour a radio may transmit, the duty cycle: 10 % in the European sub-band both Meshtastic and MeshCore use by default, 100 % in the US, where the community still expects each node to keep its share small. Knit keeps LoRa for short, time-sensitive messages.

## Two kinds of board

Meshtastic and MeshCore are two separate open-source firmwares for the same kinds of LoRa board, each with its own network. Their radios don't understand each other, so a Meshtastic board and a MeshCore board never exchange packets, even side by side.

| | Meshtastic | MeshCore |
| --- | --- | --- |
| Firmware | Meshtastic; Knit is tuned for 2.8 | MeshCore companion firmware with Bluetooth, 1.15.0 or later; checked against 1.18.0 |
| How Knit talks to it | Meshtastic's phone interface, the one the Meshtastic app uses | MeshCore's companion protocol, the one MeshCore apps use |
| Your own Nearby posts | One packet, about 100 bytes of text | Up to two packets, about 184 bytes of text |
| Your direct messages | One packet, 160 bytes of text | One packet, about 97 bytes of text |
| How far a DM goes | To the contact's board, repeated by up to 3 Meshtastic nodes | Along the route the board has learned, through MeshCore repeaters |
| Who enforces the duty cycle | The firmware, and Knit below it | Knit, from the board's frequency |
| Its public channel in Knit | The Meshtastic room | The MeshCore room |

You pair the board in Android's Bluetooth settings first, then pick it in Knit under Settings › Use a LoRa radio. Knit uses one board at a time: picking a board of the other kind lets go of the first. Your contacts don't need the same kind as you to reach you, since every message still travels the phone mesh and relays, but LoRa only joins two boards of the same kind.

## What goes over LoRa

On either kind of board, the board sends only what you wrote. Everything it hears goes into the phone mesh as usual.

| Carried over LoRa | Stays on the phone radios, catch-up and relays |
| --- | --- |
| Your own Nearby room posts that fit (one packet on Meshtastic, two on MeshCore), within 15 minutes of writing them | Longer room posts, replies and anything with an attachment |
| Your direct messages that fit one packet, to contacts whose board Knit knows | Group chats, and every group change and key |
| Delivery ticks and reactions for those direct messages | Nearby room reactions and room delivery ticks |
| | Pictures, voice notes and files |
| | Profiles, typing indicators, and anything someone else wrote |

LoRa carries an extra copy: every message still travels the phone mesh and any relay you use, exactly as without a board. When the person you're writing to was last heard only over LoRa, the chat says which kinds of message won't reach them that way.

## Phones without a board

When your board hears a room post from far away, your phone handles it like any other message and passes it on over Bluetooth and Wi-Fi Aware, so friends without a board see it too.

```mermaid
flowchart LR
    F["Far phone"] -->|Bluetooth| FB["Far board"]
    FB -->|"LoRa, kilometres"| YB["Your board"]
    YB -->|Bluetooth| Y["Your phone"]
    Y -->|"Bluetooth or Wi-Fi Aware"| N["Friend without a board"]
```

Your board doesn't send your friend's posts, though. Theirs reach the far side through phones, a relay, or someone walking over. A LoRa DM goes to one board and its phone, so a contact without a board gets nothing over LoRa. Profiles don't ride LoRa either, so a post from someone your mesh has never had a profile from waits for one before it's shown.

## Meshtastic boards

### How Knit talks to the board

Knit connects to the board over Bluetooth Low Energy through Meshtastic's own phone interface. A Meshtastic board serves one phone at a time, so the Meshtastic app has to let go of it.

Knit's packets use the `PRIVATE_APP` port, so stock Meshtastic apps don't show them as text, and every packet states a hop limit of 3. Firmware 2.8 reads a missing hop limit as zero, which would stop any other board repeating it. When the board drops out, Knit tries three direct reconnects, then lets Android's Bluetooth controller reconnect at low power once the board advertises again.

### Setting a board up

The "Set up this board for Knit" button configures the board through Meshtastic's admin interface in one transaction:

- It adds a secondary channel called Knit in the first free slot. The primary channel, slot 0, is never touched.
- It stretches the board's node info, position and telemetry broadcasts to every 6 hours.
- It sets the rebroadcast mode to `LOCAL_ONLY`, so the board keeps repeating its own channels, Knit's included, and stops repeating channels it can't decrypt.
- It renames the board "Knit abcd" (short name "Knit"), never your own name, and on firmware 2.6.9 and later marks it unmessagable.
- It turns off encryption on Knit's channel if another app turned it on.

Restore puts back everything the setup changed.

The Knit channel's key is derived from a public value, so every Knit board has the same one and any two meet without exchanging anything. With the primary channel left alone, a stock board stays on the public frequency, where Meshtastic nodes on their default rebroadcast mode repeat Knit's packets without being able to read them. Two boards only hear each other on the same modem preset, which Knit leaves to you, and renaming the primary channel moves the radio to another frequency. The radio screen points out both.

In the US, Australia and New Zealand you can choose "Set up on a dedicated frequency" instead. It does everything above and also pins the radio to a slot derived from the channel name, so every Knit board set up this way lands on the same one. Stock nodes no longer relay your packets there, and in return Knit lifts its own politeness cap (see below).

### Fitting a message into one packet

A Meshtastic packet holds at most 231 bytes of Knit data, or 228 until the board reports its Bluetooth packet size. Nothing Knit sends over a Meshtastic board is split across packets.

A Nearby room post goes out as the same signed message the phone radios carry, compacted and compressed, with the author's signature unchanged so any Knit phone can verify it. With the signature and header inside, one packet holds about 100 bytes of text that won't compress, more of ordinary prose, and the composer warns past that point. Firmware 2.8 adds its own 66-byte signature to broadcasts small enough to take one, so Knit pads a post a few bytes past that size where that saves airtime. On a board set not to sign its packets, a post can hold up to 200 bytes, and Knit stops budgeting airtime for a signature the board never sends.

A direct message goes as a compact copy sealed for one recipient, in one packet addressed to their board. Meshtastic's encryption caps that packet at 219 bytes, and Knit's seal and header take 51 of them, leaving 168 for the message. The composer's hint for a DM is 160 bytes of text. A quoted reply or an attachment reference doesn't fit in what's left, so a DM with either stays off LoRa.

### How a direct message travels

A DM rides LoRa only to a contact whose profile names their board and says their version of Knit takes compact DMs. It goes as a Meshtastic unicast that asks for an acknowledgement, and on firmware 2.8 the board retries it up to four more times if none comes back. Knit skips LoRa when the phone radios have a live link to that contact, or a relay heard from them in the last 15 minutes, since that copy arrives anyway.

Your chat shows two stages. When their board acknowledges the packet, the message shows the LoRa mark beside one tick: "Reached their LoRa radio". That's the radio answering, and their phone might not be connected to it. The second tick comes when their phone has the message. The receiving phone batches up to nine ticks into one packet.

A board can lose a packet while no phone is connected to it, so for a DM still without its second tick, Knit sends it again 15 minutes later, then at gaps that double up to every 4 hours, until the tick arrives. Once their board answers one of these, the other messages still waiting for that contact follow straight behind it, instead of each waiting its own turn.

If your board refuses a DM because it lacks the public key of the contact's board, Knit can write that key to it from the contact's Knit profile. The contact then shows as a favourite in Meshtastic apps connected to your board.

### Sharing the air

Knit budgets its own airtime over a rolling 15-minute window. The allowance is the lower of your region's duty cycle and a 10 % politeness cap, halved for safety:

| Board | Knit's allowance per 15 minutes |
| --- | --- |
| US, EU 868 and most regions, shared frequency | 45 seconds (5 %) |
| EU 866 (2.5 % duty cycle) | about 11 seconds |
| US, Australia or New Zealand, dedicated frequency | 7.5 minutes (half of the 100 % the region allows) |

At LongFast, 45 seconds is roughly 20 full-size packets. Each packet is priced with the firmware's signature and encryption overhead included. A DM is admitted only if all five of its possible airings fit, and the unused ones are refunded when the recipient's board answers. The firmware enforces the legal duty cycle itself, and when it refuses a send, Knit backs off for a minute.

Packets leave at least 3 seconds apart. DMs, their ticks and reactions go before room posts, and a full queue of 32 drops room posts first. Your room posts also wait while the board reports its channel at least 40 % busy, the level where Meshtastic firmware holds back its own routine traffic, and a post still waiting 15 minutes after you wrote it doesn't go over LoRa. Posts to the Meshtastic room and the auto-reply described below go out only while Knit's total stays under half the allowance. The radio screen shows how much of the window is spent, and a chat says when the budget or a busy channel is delaying someone reachable only over LoRa.

### What a listener on the band sees

Anyone with a radio on the same frequency and preset can record what Knit sends. Nearby room posts are plaintext by design, on LoRa as on the phone radios, and the Knit channel key is public, so a listener running Knit's code can read them. Each post is still signed, so nobody can alter it or post under your name.

Direct messages, their ticks and their reactions stay sealed. Knit seals the compact copy with a key only you and the contact share, derived from your two Knit identity keys, and Meshtastic firmware 2.8 wraps it again in PKI encryption to the recipient's board. That pair key doesn't change, so unlike the copy on other paths, which the ratchet seals, the LoRa copy has no forward secrecy. The outside of the packet stays visible at kilometre range: your board's node number, the recipient's board, the time and the size. Your Knit profile names your board's node number, so anyone holding your profile can match the board to you.

The "Private messages over LoRa" switch on the LoRa radio screen is on by default. Off, your phone sends no DMs over LoRa and stops telling contacts that your board takes them. Your Nearby posts still ride LoRa, and your DMs keep travelling every other way. The switch works the same way on a MeshCore board.

### The Meshtastic room and other Meshtastic users

Pairing a board also adds a Meshtastic room to your chat list, a mirror of the board's primary channel with whatever preset, name or key you gave it. It's titled with the network and the channel, such as "Meshtastic (LongFast)", and shows a radio tower so it doesn't look like one of Knit's own rooms. You can read what other Meshtastic users post there and reply. These posts never enter Knit's mesh, so a phone without a board doesn't see them.

The room sits outside Knit's encryption: the stock channel key is public, and a custom key is shared by every radio holding it. After a one-time notice, your posts go out under the board's name, "Knit abcd", with no author name added and at most one every 30 seconds.

Anyone can claim any name there. Knit matches a post to a contact by the board number in their profile and shows it as unverified, unless their board signed it (firmware 2.8.1 and later) and the signature checks out against the board key in their profile, which adds a shield. A switch hides the room, and a board on a dedicated frequency has none, since no public radio can hear it.

Knit only reads Knit traffic, so when a Meshtastic user DMs your board, Knit answers once per sender per day with a fixed line saying the node is unmonitored and part of a Knit mesh.

## MeshCore boards

MeshCore support is new in Knit 2.13.0, in every build on Google Play, F-Droid and GitHub. Room posts from a phone still on 2.13.0-alpha.1, the prerelease before it, don't reach phones on 2.13.0, and the other way round, until that phone updates. DMs aren't affected.

Most of Knit's LoRa behaviour is shared between the two kinds: the same airtime ledger, the same two-stage ticks and later re-sends for DMs, the same "Private messages over LoRa" switch. This section covers where MeshCore differs.

### How Knit talks to the board

Knit speaks MeshCore's companion protocol over Bluetooth, so the board needs companion firmware built with Bluetooth, version 1.15.0 or later. A board running repeater or room-server firmware won't connect, and the radio screen says so. Pairing asks for the board's PIN: 123456, unless the board shows another one on its screen.

A MeshCore board answers every app connected to it at once, so your MeshCore app can stay connected beside Knit. Once the board is set up for Knit, though, Knit manages its contacts, so use it with Knit alone.

### Setting a board up

Setting a MeshCore board up hands it to Knit. Before you confirm, the radio screen reads the board and says how many contacts and channels the setup will erase. Then Knit:

- erases every contact and every channel except Public. Restoring the board later doesn't bring them back;
- adds a channel for Knit, with the same public-derived key on every Knit board, so any two meet without exchanging anything;
- names the board "Knit" followed by a short code, but only the first time this phone sets it up. A board it set up before keeps whatever name it has;
- stops the board adding every radio it hears to its contacts, so its list holds only the contacts Knit gives it.

Knit never changes the board's radio settings, its PIN or its keys. It also leaves location sharing alone: if the board may share where it is, in its adverts or with contacts who ask, the setup screen says so and points you to your MeshCore app to turn it off.

Knit only acts on a board this phone set up, and every time the board connects, Knit asks it to sign a fresh challenge with its own key to show it's the same board. A board that was reset or reflashed since asks to be set up again. Restore takes Knit's contacts and channel off and puts back the settings Knit changed, where they still show Knit's values, including the board's old name unless you've renamed it since. If you forget a board while it's away, Knit cleans it up the next time it connects, unless you choose "Forget anyway".

### The board's name

On MeshCore, the board's name is the name you go by on the MeshCore network. Change it under "Name on the MeshCore network" on the radio screen, or in another MeshCore app, and Knit follows it. A Meshtastic board, by contrast, always keeps Knit's "Knit abcd".

The name isn't encrypted. Anyone nearby sees it as the board's Bluetooth name once the board restarts, any MeshCore radio in range reads it in the board's adverts, which go out when you press its button or another app asks, and it goes in front of every post you make on the Public channel. Servers that listen to the radio keep it. A name can't contain ": ", which other radios would read as the start of a post.

### Room posts

Your own Nearby room posts go out on Knit's channel, flooded across the MeshCore network: every repeater that hears one airs it once more, within the board's default region scope. Knit never changes that scope, and the radio screen shows whether one is set.

A post goes in up to two packets. To fit, Knit writes the author as a short prefix of their Knit ID, which a receiving phone matches against the keys it holds, and the post keeps its full signature. Each of the two packets carries a fingerprint of the other, so a stranger can't pair their own packet with half of yours. Two packets hold about 184 bytes of text, and one about 50. When the airtime left for floods (below) fits only one packet or none, the composer's limit drops to match. MeshCore apps holding Knit's channel show nothing for these posts.

The radio screen's count of Knit radios in range counts boards whose posts arrived straight from them, without a repeater, and whose signatures check out against a key your phone knows.

### Direct messages

A DM rides a MeshCore board only to a direct contact: someone you've accepted, verified or written to. Their phone puts their board's key in the sealed copy of their profile that only direct contacts receive, together with the board's own signature over their Knit ID, so nobody can claim a board that isn't theirs.

A MeshCore board drops a DM from a sender it doesn't know, so each phone writes its Knit contacts' board keys into its own board, as favourites named "Knit" and a short code, never a display name. A DM gets through once both phones have the other as a contact. The compact copy holds about 105 bytes, so the composer's hint for a DM is about 97 bytes of text, and a DM with a quoted reply or an attachment stays off LoRa.

MeshCore boards learn routes through repeaters on their own, and Knit follows them:

1. If your board knows a route to the contact's board, the DM goes along it.
2. If that goes unanswered, or no route is known, Knit tries the contact as a direct neighbour, twice.
3. If neither answer comes and the DM still needs LoRa, because there's no live link, no relay copy and no second tick, Knit lets it flood the MeshCore network once. When it arrives, the boards learn a route for next time.

A DM never floods twice. Your board acknowledges a DM to you along the route it knows back to the sender's board. The chat shows the same two stages as on Meshtastic, and Knit's later re-sends of a DM still without its second tick work the same way.

### Sharing the air

MeshCore firmware has no regional duty cycle of its own, only a 50 % cap on its transmit time. So Knit works the legal limit out from the board's frequency and bandwidth, and applies it two ways:

- **Knit's own allowance** is worked out as on Meshtastic: the lower of the band's duty cycle and a 10 % politeness cap, halved for safety, over a rolling 15 minutes.
- **The law over the past hour.** On a band with a duty-cycle limit, Knit tracks how long the board has transmitted over the past hour, counting every app's sends, its acknowledgements and its route replies, and holds every Knit packet while that reaches the band's limit. It counts only the airtime it saw: a board Knit meets for the first time starts at zero, and time the board spent switched off or out of Knit's reach isn't assumed to have been spent transmitting. What Knit saw stays counted across an app restart or a board restart. On a band with no duty limit, such as in the US, or a frequency Knit can't place, this check never holds anything back.

Floods cost the network more, since every repeater sends them again, so room posts and posts to the MeshCore room may use only 15 % of Knit's allowance. Knit counts its own board's transmissions, never the repeaters':

| Board's frequency | Knit's allowance per 15 minutes | Of which floods |
| --- | --- | --- |
| Europe and UK default (869.4–869.65 MHz, 10 %) | 45 seconds | about 7 seconds: roughly five two-packet posts |
| A European 1 % sub-band | 4.5 seconds | under a second: no two-packet post fits |
| USA and Canada, Australia, New Zealand | 45 seconds | about 7 seconds |
| A band Knit has no figure for, such as the Asia-Pacific presets | almost nothing (counted as 0.1 %) | none |

Staying within your region's rules is still up to you: Knit's check is a safeguard, not a guarantee. Its figures for the European sub-bands are still being checked against the ETSI EN 300 220 standard. There's no dedicated-frequency setup on MeshCore. Room posts also wait while the board's own counters show the channel at least 40 % busy, as on Meshtastic.

### What a listener on the band sees

Room posts are plaintext and signed, as on Meshtastic: anyone with a radio and Knit's code can read them, and nobody can alter them or post under your name. Because they flood, they travel further than the radios near you, and some MeshCore radios pass what they hear to servers on the Internet.

A DM's compact copy is sealed by Knit with the same pair key as on Meshtastic, and MeshCore encrypts it again between the two boards. The outside stays visible: short hashes identifying the two boards, the repeaters on its route, the time and the size. As on Meshtastic, the LoRa copy has no forward secrecy.

Your board's key reaches only your direct contacts, inside your sealed profile: strangers and people you've blocked don't get it from Knit. Your board's adverts still carry its key and name, and its position if it shares one, to any MeshCore radio in range.

### The MeshCore room

Pairing a MeshCore board adds a MeshCore room to your chat list, titled with the channel, such as "MeshCore (Public)", that mirrors the board's Public channel both ways. The MeshCore room switch on the radio screen hides it; off, Knit ignores that channel, and the board still carries Knit's own messages. Posts in the room never enter Knit's mesh.

Nothing in the room is end-to-end encrypted. On the standard Public channel the key is public, so anyone with a radio can read it. A MeshCore post carries only a name its sender chose, so Knit never verifies one: a name that matches someone you know is marked as not verified as them.

Before your first post, a notice explains who can read it. Each post goes out as your board's name, a colon and your text, at most one every 30 seconds and up to 160 bytes less the name and ": " (149 bytes of text under "Knit abcd"). If another app renamed the board since you agreed, Knit holds the post and asks you to check the name first. The room follows MeshCore's own conventions:

- **Replies** go out as `@[Name]` ahead of your text, the form MeshCore apps write. A post that tags your board's name alerts you on Knit's Mentions notification channel.
- **Reactions** use MeshCore One's format. Each one is a post that tells everyone in range which post you reacted to. Changing your emoji sends a new reaction, and removing one only removes it on your phone.

Knit doesn't read DMs that MeshCore users send your board and doesn't answer them.

## Going deeper

- [LoRa bridge reference](https://github.com/getknit/knit/blob/main/.agents/context/lora-bridge.md) has the full mechanism for both kinds of board, firmware measurements included.
- [LoRa decision index](https://github.com/getknit/knit/blob/main/.agents/context/lora.md) maps each part of the code to the decisions behind it.
- [The MeshCore decision](https://github.com/getknit/knit/blob/main/.agents/memory/decisions/2026-11-gsqu-a-meshcore-board-is-a-second-lora-plane-over-one-neutral-core.md) records how MeshCore support was designed, stage by stage.
- [The LoRa plane's code](https://github.com/getknit/knit/tree/main/app/src/main/java/app/getknit/knit/mesh/lora), with the MeshCore client in [`meshcore/`](https://github.com/getknit/knit/tree/main/app/src/main/java/app/getknit/knit/mesh/lora/meshcore), is where to start reading the source.
- [What Knit encrypts, and what stays visible](https://getknit.app/docs/encryption) covers encryption across the app.
- [Meshtastic radio settings](https://meshtastic.org/docs/overview/radio-settings/) explains presets, regions and channels from Meshtastic's side, and [MeshCore's repository](https://github.com/meshcore-dev/MeshCore) has its firmware and documentation.
- [The radios Knit uses](The-radios-Knit-uses) and [What an Internet relay can see](What-an-Internet-relay-can-see) cover the other paths.
