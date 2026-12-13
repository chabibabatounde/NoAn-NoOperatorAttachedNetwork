# NoAn — No Operator Attached Network

> **A network with no operator. Your data, your airwaves.**

🇫🇷 [Version française](Readme.fr.md)

---

## The idea

**NoAn lets anyone quickly deploy their own radio network, wherever they are, to send small amounts of data — simply and at minimal cost.**

No telecom operator, no subscription, no SIM card, no cloud dependency: a few electronic boards at around twenty euros each, an antenna, an old computer or a Raspberry Pi, and your network is up and running — in the city or deep in the countryside, wherever there is no mobile coverage.

NoAn is designed for **small but useful** data: a temperature, an alert, a level, a position, a state, a short message.

---

## What is it for?

NoAn is ideal for:

- **IoT** — connected sensors, autonomous devices, extended home automation;
- **remote surveillance** — intrusion alerts, door or gate opening, presence detection, monitoring of isolated sites;
- **passive monitoring** — regular readings with no human intervention: weather, water level in a tank or a river, soil moisture, temperature in a greenhouse or a cold room, battery or solar panel status;
- **areas without coverage** — farms, construction sites, mountain huts, remote land, disaster zones;
- **experimentation and learning** — understand and build a real network, from the radio all the way to the server.

NoAn is **not** meant for video, voice or large files: it is a small-data network.

---

## Principles

- **Simple** — common hardware (ESP32, Arduino), the Arduino IDE, a server on any PC.
- **Long range** — several kilometers between an END DEVICE and a BASE STATION, thanks to LoRa.
- **Fast to deploy** — BASE STATIONS are "dumb" and interchangeable: add them, move them, nothing to reconfigure.
- **Autonomous** — works without Internet; the Internet connection is optional.
- **Under your control** — all data goes through **your** DATA CENTER and stays with you.
- **Open** — protocol, code and hardware choices are documented and free.

---

## Architecture

A NoAn network is built from three building blocks: **END DEVICES**, **BASE STATIONS** and the **DATA CENTER**.

```
          ┌───────────────────────────────────────────────┐
          │              DATA CENTER — remote             │   (optional)
          │            Internet · multi-network           │
          │                   dashboard                   │
          └───────────────────────┬───────────────────────┘
                                  │ Internet
          ┌───────────────────────┴───────────────────────┐
          │              DATA CENTER — local              │
          │               PC / Raspberry Pi               │
          │            routing · auth · storage           │
          └──────┬────────────────┬────────────────┬──────┘
            USB/serial        Wi-Fi/IP            GSM
                 │                │                │
          ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐
          │     BASE    │  │     BASE    │  │     BASE    │
          │  STATION 0  │  │  STATION 1  │  │  STATION 2  │
          │   (wired)   │  │             │  │             │
          └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       ~ ~ ~ ~ ~ ~ ~ ~ ~ Radio LoRa 868 MHz ~ ~ ~ ~ ~ ~ ~ ~ ~
             │      │           │           │           │
           ┌─┴──┐ ┌─┴──┐      ┌─┴──┐      ┌─┴──┐      ┌─┴──┐
           │ A  │ │ B  │      │ C  │      │ D  │      │ E  │   END DEVICES
           └────┘ └────┘      └────┘      └────┘      └────┘
```

### Roles

| Building block | What it does | Typical hardware | Folder |
|---|---|---|---|
| **END DEVICE** | The field device: reads sensors or drives an actuator, sends and receives small radio messages. Can sleep to save battery. | Heltec WiFi LoRa 32, Arduino + LoRa shield, nRF52840 boards | `end_device/` |
| **BASE STATION** | The network's antenna: listens to the radio and forwards every received message to the DATA CENTER, along with signal quality (RSSI, SNR). Also relays messages from the DATA CENTER to END DEVICES. Makes no decisions. | Heltec WiFi LoRa 32 | `base_station/` |
| **Wired BASE STATION** | A BASE STATION plugged directly into the local DATA CENTER over USB/serial, without Wi-Fi. Ideal to get started. | Heltec WiFi LoRa 32, Arduino + Dragino shield | `base_station/` |
| **GSM BASE STATION** | An isolated BASE STATION, out of Wi-Fi range, that reaches the DATA CENTER through the mobile network. Covers a remote site (field, mountain hut, construction site) with a single SIM card, however many END DEVICES are around. | Heltec WiFi LoRa 32 + 4G / LTE-M cellular modem | `base_station/` |
| **DATA CENTER — local** | The brain of the network, on site: authenticates END DEVICES, removes duplicates, stores data, routes messages, queues outgoing messages. Works without Internet. | PC, Raspberry Pi, mini-PC | `datacenter/local/` |
| **DATA CENTER — remote** | Optional, reachable over the Internet: aggregates one or several NoAn networks, backs up data, provides remote access. | Online server, VPS | `datacenter/remote/` |

### How it works

- **First come, first served** — an END DEVICE is not attached to any particular BASE STATION. It transmits, and every BASE STATION in range forwards its message. The DATA CENTER keeps the first copy, drops duplicates and remembers which BASE STATION hears that END DEVICE best, to reply to it later.
- **Everything goes through the DATA CENTER** — even messages from one END DEVICE to another. END DEVICES and BASE STATIONS stay simple; all the intelligence lives in one place, easy to evolve.
- **Stateless BASE STATIONS** — a BASE STATION can be added, moved or removed at any time, with nothing to reconfigure.
- **Local first, remote second** — the network runs entirely on the local DATA CENTER; the remote DATA CENTER only extends access and backup over the Internet.
- **Three possible links between BASE STATION and DATA CENTER** — USB/serial (wired BASE STATION), Wi-Fi/IP, or GSM for isolated sites. The choice of link changes nothing for END DEVICES: they always speak the same radio and the same protocol.
- **GSM remains optional** — END DEVICES never depend on an operator. Only an isolated BASE STATION may, if needed, use the mobile network to reach the DATA CENTER: one SIM card for a whole area, instead of one per sensor.

---

## Message types

| Type | Direction | Example |
|---|---|---|
| **E2M** — *End to Master* | END DEVICE → DATA CENTER | a sensor sends a reading |
| **E2E** — *End to End* | END DEVICE → DATA CENTER → END DEVICE | END DEVICE A sends a message to END DEVICE B |
| **M2E** — *Master to End* | DATA CENTER → END DEVICE | the DATA CENTER sends a command to an actuator |
| **ACK** | both ways | delivery acknowledgment |

**Battery-powered END DEVICES:** they sleep most of the time and cannot listen continuously. After each transmission, an END DEVICE opens a short **receive window**; the DATA CENTER uses it to deliver any queued messages. A mains-powered END DEVICE can listen continuously.

---

## Packet format (draft)

All packets share a compact 7-byte binary header:

```
┌──────────┬───────────┬─────────────┬───────────┬─────────────────────┐
│ ver|type │  source   │ destination │ sequence  │       payload       │
│  1 byte  │  2 bytes  │   2 bytes   │  2 bytes  │  up to ~200 bytes   │
└──────────┴───────────┴─────────────┴───────────┴─────────────────────┘
```

> ⚠️ The protocol is a draft and will change until version 1.0.

---

## Expected performance

| | Typical value |
|---|---|
| Range, urban | 1 to 3 km |
| Range, rural | 5 to 15 km |
| Range, line of sight (BASE STATION on a high point) | 20 to 50 km and more |
| Data rate | 0.3 to ~20 kbit/s depending on settings |

---

## Radio and regulations

NoAn uses license-free bands.
In the long run, the radio layer will be separated from the protocol: NoAn will be able to run on LoRa, but also on other modulations (GFSK, etc.).

---

## Security

*To be completed.*

---

## Repository structure

```
NoAn-NoOperatorAttachedNetwork/
├── end_device/          # END DEVICE firmware
│   ├── tx/              # transmission
│   ├── rx/              # reception
│   └── encryption/      # encryption
├── base_station/        # BASE STATION firmware
│   ├── tx/
│   ├── rx/
│   └── encryption/
├── datacenter/
│   ├── local/           # local DATA CENTER (routing, authentication, storage)
│   └── remote/          # remote DATA CENTER (optional, over the Internet)
├── LICENSE
├── Readme.md            # English version
└── Readme.fr.md         # French version
```

---

## Contributing

NoAn is a DIY project, and all contributions are welcome:

- test it on new boards and share your range results;
- improve the firmware or the DATA CENTER;
- write guides and documentation;
- open *issues* to suggest ideas or ask questions.

Before any major change, please open an *issue* first to discuss it.

---

## License

MIT — see [`LICENSE`](LICENSE).

---

**NoAn — No Operator Attached Network.**
*Small data, long range, no operator.*
