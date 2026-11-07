Send someone a photo in Knit and their phone will often show your words first, with "Photo appears once a device that has it is reachable" where the picture will go. That's on purpose. A message and its picture travel separately: the message is small and spreads through the mesh straight away, and the picture's bytes follow only when a phone asks a neighbour that has them.

This page follows that second trip, which voice messages, videos and files take too. For the first trip, see [How a message crosses the mesh](How-a-message-crosses-the-mesh).

*Checked against Knit 2.11.0-beta.0.*

## A message names its picture by hash

When you attach a picture, Knit prepares it (the last sections cover how), stores it in its encrypted database and computes the SHA-256 hash of the stored bytes. That hash is the picture's address. The message carries the address and the picture's type, and the bytes stay on your phone until someone asks for them.

A phone that receives the message and lacks those bytes starts asking. When bytes arrive, it hashes them again and keeps them only if the result matches, so a neighbour can't pass off a different picture. Because the address comes from the content, every phone holding the picture holds identical bytes, and any of them can serve it.

In direct and group chats, the picture is sealed before it's hashed. Knit encrypts it with AES-256-GCM under a fresh random key, and the key travels inside the end-to-end encrypted message. The address names the sealed copy, so every phone that carries or serves it handles only ciphertext. Posts in the Nearby room are plaintext by design, and so are their pictures.

A picture you send again reuses its first sealed copy, which is why a carrying phone can tell when two messages point at the same file. [What Knit encrypts, and what stays visible](https://getknit.app/docs/encryption) lists that among the details that stay visible.

## Why the text arrives first

A message is a few hundred bytes. A camera photo comes to roughly 200 to 400 KB after Knit prepares it. Flooding pictures the way messages are flooded would spend every radio's airtime on copies most phones never need, so the message floods and the picture moves only on request, one hop at a time.

Here's what happens when Alice sends Bob a photo and Carol's phone is linked to both:

```mermaid
sequenceDiagram
    participant A as Alice (author)
    participant B as Bob (recipient)
    participant C as Carol (carrier)
    A->>B: Message naming the photo's hash
    A->>C: The same message, flooded
    Note over B: Text shows now, photo is missing
    B->>A: Which of you holds this hash?
    B->>C: Which of you holds this hash?
    A-->>B: I have it
    B->>A: Send it
    A->>B: The photo, in chunks
    C-->>B: I don't (arrives later, changes nothing)
    Note over B: Hash checks out, photo shows
```

Over Wi-Fi Aware, the wait between the text and the photo is a matter of seconds. Over Bluetooth, a 410 KB photo between two Android phones took under half a minute in testing with a screen on. When no phone in reach holds the picture, the text waits on its own until one comes along.

## Who a phone asks

A phone holding a picture sends it only to a neighbour that has just asked for it. A holder can't tell whether a neighbour already has a copy on its way from someone else, so pushing would give every receiver one copy per neighbour.

Asking takes two steps. First the phone asks its linked neighbours which of them hold the picture. Each answers that it has it, is already sending it, is fetching it itself, or doesn't have it. The question moves no bytes.

Then the phone asks one holder for the bytes, picking by radio first and by how busy each holder is:

1. a neighbour with a Wi-Fi Aware connection already open
2. one reachable over Wi-Fi Aware
3. one on an ordinary Bluetooth link
4. one on a long-range Bluetooth link

If the picture's author says it has it, the phone asks the author at once, unless a neighbour still to answer could offer a faster radio. A holder that said yes and then goes quiet is asked again before the phone looks elsewhere. Only a no, a lost link or a timeout moves it on to the next holder.

Older versions of Knit don't answer the question. With those neighbours, the phone asks the likeliest holder alone: the author, then a Wi-Fi Aware neighbour, then the phone the message came through. It asks the rest after 5 seconds. Asking everyone at once would bring several full copies.

When no neighbour holds the picture, the phone asks its neighbours to fetch it on its behalf, and each of them asks its own. The request spreads at most three phones deep, which still reaches a holder four links away. For a direct message, it also lapses when the message itself stops being carried, 24 hours after it was sent.

The phone searches again every minute and whenever a new neighbour links. When search after search turns up nobody, it waits longer between tries, up to several hours, though a neighbour that links is still asked right away.

## When several phones want the same picture

A group photo is the usual case: every member linked to the author asks within milliseconds of the others. Over Bluetooth, two copies sent at once share one radio, so both arrive late. A holder therefore sends one Bluetooth copy of a picture at a time, and members of the conversation go before carriers.

The second asker waits in line. Its phone is told the picture is already being sent, with an estimate of when its copy will arrive, so it doesn't go looking for another holder. When the first copy finishes, stalls for 15 seconds, or runs well past its estimate, the fastest phone in line goes next. Once the first member has the picture, it can serve the others too.

## Carriers hold pictures for people out of range

When a carried message names a picture, the carrying phone fetches the picture too, so someone who arrives after the author has left can still get it. It keeps the picture for as long as it carries the message: up to 24 hours for direct and group messages, and 6 hours for Nearby room posts.

A direct or group picture stays sealed on the carrier, whose phone never gets the key. A room picture is plaintext, like its post.

Each phone spends at most 128 MiB on pictures it holds only for other people. Past that, it carries the messages without their pictures until older ones expire.

A carrier also stands back when its copy would slow down the person a picture is for. If a direct message's recipient is linked to the carrier, the carrier waits up to 10 minutes before fetching, since the recipient is most likely fetching from the author right then. A carrier outside a group waits the same way while the author is linked to it. If the recipient asks the carrier directly, it fetches at once on their behalf.

## Which radio carries the bytes

The holder picks the route when it sends:

| Situation | Route |
| --- | --- |
| A Wi-Fi Aware connection to the asker is already open | That connection, at any size |
| 128 KiB or more, no Wi-Fi Aware connection open | Knit opens one and waits up to 10 seconds for it, then falls back to Bluetooth |
| Smaller than 128 KiB | The Bluetooth link. Opening a Wi-Fi Aware connection takes 1 to 4 seconds, longer than Bluetooth needs for a small file |

Over Bluetooth, the file goes in chunks of up to 16 KiB. The receiver reports how much it holds as chunks land, and the sender keeps only about one round trip of data queued ahead, so the file moves as fast as the link drains and a chat message sent mid-photo waits behind a short queue. While either screen is on, two Android phones agree on a faster connection, which is where the photo timing above comes from. A link in long-range mode moves files at about 1 KiB a second.

Because Bluetooth can be slow, Settings has "Ask before large Bluetooth downloads". By default, an attachment over 1 MB that only Bluetooth can bring shows "Tap to download" and waits for you. Over Wi-Fi Aware it downloads by itself. You can raise the limit to 5 MB or turn it off. Low-power mode turns Wi-Fi Aware off, so with it on, pictures come over Bluetooth.

An optional Meshtastic LoRa board never carries pictures or files. [LoRa and Meshtastic](LoRa-and-Meshtastic) covers what it does carry.

If you've added an Internet relay, which is also optional, direct and group pictures can travel through it, sealed. Knit holds a picture back from the relay while the radios are delivering it, and a direct message's photo that has reached the other phone over Bluetooth or Wi-Fi Aware never goes up. In a conversation that uses relays, a photo too large for the relay's attachment limit is re-encoded smaller when you send it. [What an Internet relay can see](What-an-Internet-relay-can-see) has the rest.

For a file too large to attach, a direct message's menu offers Direct file send. The two phones set up a Wi-Fi Direct connection for that one file, up to 8 GiB, with Wi-Fi Aware paused while it moves. The stream is encrypted, the file lands in the receiver's Downloads folder, and it never crosses the mesh.

## A dropped link picks up where it stopped

A Bluetooth link at the edge of range can drop every few minutes. When one drops mid-file, the receiver keeps what arrived, if that's at least 16 KiB, and its next request says how many bytes it has. The holder sends only the rest, and any holder can finish what another started, since the bytes are the same everywhere. The joined file is checked against its hash, and if it doesn't match, the phone starts again from zero.

A phone keeps up to 8 partial files, 32 MiB in all, for an hour after their last bytes arrived, and clears them whenever the mesh restarts.

While bytes arrive, the picture's bubble shows a ring that fills, with a count such as "180 KB of 410 KB", so you can tell a slow transfer from a stalled one. The total comes from the size the sender states when the transfer starts.

## What Knit does to a picture before it's sent

Every attachment is capped at 8 MiB. Within that, Knit prepares each kind differently:

| Attachment | What Knit sends |
| --- | --- |
| Photo | At most 1,280 px on its long edge, re-encoded as JPEG at quality 85 (WebP if it has transparency) |
| Photo already within that size, upright and no sharper than quality 85 | Its own pixels, with metadata removed |
| GIF | An animated WebP, at most 480 px and 15 frames a second |
| Animated WebP | Kept as is, with metadata removed, up to 512 px, 200 frames and 1 MiB. Larger ones, and animated PNGs, become an animated WebP like a GIF |
| Video | 480p at 30 frames a second, about 400 kbps, the first 61 seconds. About 3 MB, with metadata dropped except orientation |
| Voice message | As recorded |
| Any other file | As is, in direct and group chats only |

Re-encoding writes a new image from the pixels, so the camera's EXIF data, location included, stays behind. A photo that skips re-encoding keeps only what a decoder needs to draw the same pixels in the same colours. EXIF, XMP, comments and anything appended after the image, such as a motion photo's video clip, are removed, and a photo with anything the stripper doesn't fully understand is re-encoded instead. Other files are sent untouched, metadata and all, unless their bytes turn out to be an image, which Knit then treats as one.

## Pictures in the Nearby room

A room post can carry a picture, a short video, or a link preview card. The room's composer doesn't offer voice messages or files. If a modified app attaches anything else, receiving and carrying phones drop it and never fetch it.

Before a picture or video goes into the room, your phone checks it with an on-device image model, and it isn't posted if flagged. Every receiving phone screens pictures on arrival too: room pictures as they land, and direct and group pictures once they're decrypted. Videos are screened frame by frame. With Content filtering on, which is the default, a flagged picture is blurred until you tap it. Screening runs entirely on the phone, and voice messages and files aren't screened.

## Going deeper

- [How a picture is fetched over Bluetooth](https://github.com/getknit/knit/blob/main/docs/PICTURE_FETCH_BLUETOOTH.md) walks through the holder question, the queue and the pacing step by step.
- [The Bluetooth plane](https://github.com/getknit/knit/blob/main/docs/BLUETOOTH_PLANE.md) covers link speeds, long-range mode and how a file is paced.
- [Blob exchange and custody reference](https://github.com/getknit/knit/blob/main/.agents/context/blobs.md) indexes every rule above to the decision record behind it.
- [On-device content moderation](https://github.com/getknit/knit/blob/main/docs/CONTENT_MODERATION.md) explains what is screened, where, and when.
- [How Knit uses Bluetooth and Wi-Fi Aware](https://getknit.app/docs/bluetooth-and-wifi-aware) describes the two radios from a user's side.
- [The radios Knit uses](The-radios-Knit-uses) goes further into each radio.
