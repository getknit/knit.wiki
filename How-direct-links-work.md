A direct link joins your phone straight to one contact's phone, over the Internet or over a Wi-Fi network you share. Knit opens one for two reasons. It can rescue something the relays are struggling with, such as a message a relay is slow to deliver or a photo no relay will take. It can also speed things up, moving a large file between two phones on the same Wi-Fi at Wi-Fi speed instead of over Bluetooth. It closes the link again a few minutes after it goes quiet.

Direct links are off until you turn on **Connect directly to contacts** in Settings › Connections. Knit only opens one when both of you have it on. The slim APK leaves direct links out.

*Checked against Knit 2.14.0.*

## What a direct link is

A direct link is a UDP connection between two phones, encrypted end to end, with no server in the middle. Knit doesn't run a TURN server or any other kind of fallback that forwards the traffic. If the two phones can't reach each other directly, there's no link, and your messages keep going the way they went before.

| | Internet relay | Direct link |
| --- | --- | --- |
| Who it connects | Everyone who uses the same relay | You and one contact |
| What sits in the middle | The relay, which stores sealed copies | Nothing but the networks between you |
| When it runs | All the time, while relays are on | On demand, closed after 3 idle minutes |
| What it carries | Sealed direct and group messages and their pictures | Only what's between the two of you |
| What the other side learns | The relay sees your IP address | Your contact's phone sees your IP address |

A direct link isn't a radio. A contact you reach only over one doesn't show as nearby, doesn't count toward Your mesh, and doesn't make the mesh look healthy. Inside Knit it's the last path on the list: when Bluetooth or Wi-Fi Aware already reaches a contact, those carry the messages.

## Who you can link with

Your phone offers a link only to a contact who meets all of these:

- You have an end-to-end encrypted session with them that both phones have confirmed.
- You've written to them or verified them, so a stranger can't pull your phone into a link.
- Their version of Knit supports direct links.
- You haven't blocked them.

Your phone answers an offer only while your own switch is on, and only from a contact who meets the same tests. Knit drops a blocked contact's offer without opening it.

The switch is per phone and isn't part of a backup, so a restored phone starts with it off. Turning it off, or pausing the mesh, closes every link at once.

## When Knit opens one

A direct link does two jobs. When the relays can't deliver something, it's a fallback: Knit gives the relay a head start and opens a link only if that isn't enough. When a faster path is right there, it's a shortcut: two phones on the same Wi-Fi move big files over it instead of over Bluetooth, and a large download skips its tap on an unmetered network. Either way, a link only adds a path. A relay you're connected to still carries every message as it always did. Knit opens one in five situations.

| What happens | Which phone asks | How long Knit keeps trying |
| --- | --- | --- |
| A message you sent goes 20 seconds without its delivery checkmark | The sender | 15 minutes after sending |
| A photo or file in a direct message is one no connected relay will take | The sender, at once | 24 hours, about as long as the mesh keeps a copy |
| A photo or file a contact sent you still hasn't arrived a minute later | The recipient | 24 hours after the message arrived |
| You're on a walkie-talkie call and the radios have no path to the other phone | Both phones, from the first ring | Until you hang up |
| A large photo or file for a contact in Bluetooth range, while both phones share a Wi-Fi network | The sender, or a recipient waiting for it | A few seconds, then the file goes over Bluetooth |

A few more rules hold for each of these:

- **No link while a radio is enough.** The first three cases only apply while no Bluetooth or Wi-Fi Aware link joins the two phones. Once a link to that contact has come up since the message was sent, Knit doesn't open another one for the same message.
- **The 20-second wait applies to messages.** A direct message, or a post in a group you're both in, gets the relay's 20 seconds to deliver it first. Opening a link straight away would mean showing your IP address for messages the relay was about to deliver anyway.
- **Your download limits still apply.** A photo over your "Ask before large Bluetooth downloads" limit asks for a link only on an unmetered network, where it then arrives without a tap. On mobile data it waits for your tap like before.
- **A walkie call ignores the relay.** Voice is live and has no stored copy for a relay to hand on, so a call skips the 20-second wait. Every 10 seconds it renews its hold on the link, which keeps the link from closing while nobody speaks.

### Big files beside a radio

Since Knit 2.14.0, two phones in Bluetooth range that are on the same Wi-Fi network can use it for big photos and files, even if the Wi-Fi has no Internet and neither phone uses a relay. Bluetooth moves a file at tens of kilobytes a second, and a home Wi-Fi network moves it at many megabytes a second.

The sender asks for this kind of link for a direct-message attachment of 128 KiB or more when Wi-Fi Aware won't carry it. It waits up to 10 seconds for the link, and if none comes up, the file goes over Bluetooth instead. A recipient waiting on an attachment that's over its download limit asks for the link straight away.

A link like this carries only attachments. Messages stay on the radio, which costs nothing. It's also free only: if either phone's network is metered when the two phones agree to link, there's no link. A phone on a metered network turns the offer down and says why, so its contact's switch stays on and Knit asks again after 10 minutes.

## How two phones find each other

Most phones sit behind a router or a mobile carrier, neither of which accepts a connection from outside. So the two phones first swap the addresses they might be reachable at, then both send packets toward each other at the same moment. This is called hole punching. Each router sees an outgoing packet first and lets the answer back in.

```mermaid
sequenceDiagram
    participant A as Your phone
    participant L as Relay or radio link
    participant B as Contact's phone
    A->>A: Open a UDP socket and list its addresses
    A->>L: Offer: attempt id, fresh key, addresses (sealed)
    L->>B: Offer
    B->>B: Check the contact, open a socket, list its addresses
    B->>L: Answer: same id, its own fresh key, its addresses (sealed)
    L->>A: Answer
    par Both phones at once
        A->>B: Probes to each of the contact's addresses
        B->>A: Probes to each of your addresses
    end
    Note over A,B: The link is up at the first probe answered.<br/>No answer in 10 seconds and the attempt ends.
```

### The offer and the answer

The offer and the answer are small signed messages, sealed with the same end-to-end encryption as your direct messages to that contact. They travel two ways:

- Through any relay you both use that carries signals for your conversation. The relay passes them along and can't read them.
- Since Knit 2.14.0, over the two phones' own encrypted Bluetooth or Wi-Fi Aware link, when they have one. This route goes one hop only, to the contact and no further. It's why two phones beside each other can link without any relay.

Knit sends the same sealed copy down every route it can, and the contact's phone uses whichever arrives first. A signal is never flooded across the mesh, stored for later or passed on by another phone. When neither route is open, Knit sends nothing and doesn't use up a step of the conversation's encryption.

When both phones make an offer at the same time, which happens on every walkie call, the phone with the lower Knit identity keeps its own and the other answers it.

### The addresses

Each phone lists the addresses of the one socket it'll punch from, at most eight of them:

| Kind | What it is | When Knit lists it |
| --- | --- | --- |
| IPv6 | A global IPv6 address, temporary ones first | When the network has IPv6 |
| Host | The phone's own address on the local network | On Wi-Fi or Ethernet |
| Reflexive | Your public IPv4 address and port as the Internet sees them | Learnt from the relay's STUN server, asked from the punching socket itself |

The phone on the receiving end checks every address before sending anything to it. It skips any address whose kind doesn't match where it points, along with loopback, link-local and multicast addresses. That way, a modified app can't use your phone to fire packets at a third party.

A link beside a radio stays inside the Wi-Fi network. It lists only that network's own addresses, asks no STUN server, and sends only to addresses inside the network's own prefixes. If the person's VPN is the phone's default network, the link goes through the VPN and never around it.

### The punch

Both phones send a probe to every address on the other's list every 200 ms for two seconds, then every 500 ms. The link is up as soon as one probe gets an answer. If nothing answers within 10 seconds, the attempt ends. The phone that offered waits a minute before trying again, then doubles the wait each time it fails, up to 30 minutes, and starts over whenever the phone moves to a new network.

Sometimes the first answer comes back the long way, through the router's public address rather than across the local network. So for one second after the link comes up, the phones keep probing each other's local addresses and move to the first that answers.

## Keeping it private

The offer and the answer each carry 32 bytes of fresh randomness. Both phones mix the two together with the attempt's id and their identities, and get two keys from that, one for each direction. Every packet on the link is then sealed with AES-256-GCM under a counter that only goes up, so a packet that's replayed, altered or sent from anywhere else fails to open and is dropped without an answer.

The randomness travels only inside the end-to-end encrypted offer and answer, so only the two phones ever hold the link's keys. They're new for every attempt, and they're gone once the link closes.

Inside the encrypted packets, the phones say hello the same way they do over Bluetooth, naming who they are. A phone that names anyone but the expected contact ends the link. After that, messages and files run over the same framing the radios use, and they're still end-to-end encrypted as they always are.

A direct link has its own encryption and doesn't use the key exchange from [Encrypted links between phones](Encrypted-links-between-phones).

## What crosses a link

A link carries the traffic between you and that contact, in both directions, and Knit drops anything else at the link:

- Direct messages between the two of you, with their delivery and read checkmarks
- Each of your profiles
- Posts, keys and checkmarks for groups you're both in
- Attachments of conversations the contact is part of, and your own profile picture

It never carries the Nearby room, a message your phone is holding for someone else, or a group the two of you don't share. A link beside a radio carries only the attachments from that list.

A message that came over a link shows two vertical arrows and **Delivered over a direct link** or **Arrived over a direct link**, never the Internet's icon, since a link across one Wi-Fi network never leaves it. An attachment shows the link once the bytes are proven to have arrived over one. A direct-message photo proven to have arrived that way never goes up to a relay, and a relay won't need to hold it.

## When it closes

A link that has carried no message or file in either direction for 3 minutes closes. Catch-up between the two phones doesn't count, so a link that's only keeping itself in step still closes. While a link waits, it sends a small keepalive after 90 seconds of quiet, so a router doesn't forget the path before the 3 minutes are up. Knit measured those paths dying after about 2 minutes behind a home router's IPv6 firewall.

A link also ends early when:

- It sent something and heard nothing back for 65 seconds, or heard nothing at all for 200 seconds.
- Your phone switches its main network, say from Wi-Fi to mobile data. A link's socket stays on the network it started on. A link beside a radio closes when your phone leaves that Wi-Fi.
- Either of you turns the switch off or pauses the mesh.
- Your phone needs the slot for another contact. A phone holds at most two links up or being set up at once. When both are taken and a third contact is waiting, the link that's been idle longest closes, but only if it's been idle a minute or more and isn't busy with a call or a file.

If a link drops partway through a file, Knit doesn't count it as having come up, so the file gets another link. The new link picks up from the bytes that already landed.

Low-power mode neither offers links nor answers them.

## Saying no, and how often Knit asks

If your switch is off and a contact's phone offers you a link, your phone sends back a sealed "no". Their phone stops asking. It'll ask again only for something newer, such as a message sent later or the next call, or once you offer a link yourself. Your phone sends that "no" at most six times an hour to any one contact, and in low-power mode or a pause it sends nothing at all.

Your phone answers a contact as often as their links get used. Answers that came to nothing are the ones Knit limits: a punch that found no path, or a link that closed without moving anything. Your phone gives at most six of those an hour to any one contact, and handles one attempt per contact at a time.

## What it shows, and to whom

| Who | What they learn |
| --- | --- |
| The contact you link with | Your phone's IP addresses: public IPv4, global IPv6 and local network address |
| Whoever runs the networks in between | That your two IP addresses exchanged encrypted UDP packets, when and how much |
| The relay that carried the signals | Small sealed signals in your conversation, which it can't open |
| Other devices on a shared Wi-Fi, for a link beside a radio | The same as the network's operator, and no more |
| Anyone else | Nothing about the link |

Knit lists temporary IPv6 addresses first, and on a link beside a radio it leaves out the fixed IPv6 address when it has a temporary one. Over the Internet, your contact may still see both, and a public IPv4 address points roughly to where your network is. That's the reason the switch is off by default and its description in Settings says so.

Knit's field log records each attempt and each link's end: why the attempt started, the route its signal took, what happened, and the kind of path the data took. It names an address's kind, never the address itself. [Debugging Knit with logs](Debugging-Knit-with-logs) explains how to capture one.

## Going deeper

- [Direct links design](https://github.com/getknit/knit/blob/main/docs/DIRECT_LINKS.md) has every rule above as a numbered clause, with the exact packet layout, key derivation and stream.
- [ADR 2026-10.a5yj](https://github.com/getknit/knit/blob/main/.agents/memory/decisions/2026-10-a5yj-a-contact-s-direct-internet-link-is-an-on-demand.md) is the design decision and its amendments, from "relay first" to links beside a radio.
- [ADR 2026-10.vy27](https://github.com/getknit/knit/blob/main/.agents/memory/decisions/2026-10-vy27-a-dm-photo-its-recipient-provably-holds-never-goes-up-to-a-spool.md) explains why a photo proven delivered never goes up to a relay.
- [The radios Knit uses](The-radios-Knit-uses) puts direct links beside Bluetooth, Wi-Fi Aware, LoRa and relays.
- [What an Internet relay can see](What-an-Internet-relay-can-see) covers the relays that carry a link's signals.
- [How pictures and files cross the mesh](How-pictures-and-files-cross-the-mesh) follows an attachment across every path, a link included.
