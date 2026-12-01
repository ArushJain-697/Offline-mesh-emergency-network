# OMEN (Offline Mesh Emergency Network)

Encrypted messaging between laptops on the same Wi-Fi or phone hotspot, with no internet and no server. Written in C.

When a flood or blackout takes out towers and broadband, one phone hotspot can still put nearby laptops on a network. We wrote the software to let them talk.

Start it on each machine with the same password. The nodes find each other and take letter names (A, B, C…). You can message one node or everyone. Messages hop through other nodes to reach far ones, and a message to an offline node is held until it comes back. Everything is encrypted, even discovery, so without the password you can't tell the mesh is there.

## Build

```bash
sudo apt install gcc make libsodium-dev   # Debian / Ubuntu
brew install libsodium                    # macOS
```

```bash
git clone https://github.com/ArushJain-697/Offline-mesh-emergency-network.git
cd Offline-mesh-emergency-network
make build
```

On Windows use WSL2: run `wsl --install` in an admin PowerShell, then install the Ubuntu packages above.

## Run

Two terminals on one machine:

```bash
./mesh_cli 9001 mysecretpassword     # terminal 1: becomes Node A
./mesh_cli 9002 mysecretpassword     # terminal 2: joins as Node B
```

Two machines on the same Wi-Fi or hotspot usually find each other. If not, give the second one the first one's IP:

```bash
./mesh_cli 9001 mysecretpassword                     # machine 1
./mesh_cli 9002 mysecretpassword 192.168.x.x 9001    # machine 2
```

To find your IP: `ip route get 8.8.8.8 | awk '{print $7; exit}'`. On WSL2: `ip addr show eth0 | grep inet`.

With Docker:

```bash
docker compose up --build    # one node on the 10.10.0.0/24 bridge
```

Or run nodes by hand:

```bash
docker build -t omen .
docker run -it --rm --network omen_mesh_net -p 9001:9001/udp -p 9000:9000/udp omen ./mesh_cli 9001 mysecretpassword
docker run -it --rm --network omen_mesh_net -p 9002:9002/udp omen ./mesh_cli 9002 mysecretpassword
```

You get a small menu, and incoming messages print above the prompt:

```
1) Send message
2) Broadcast
3) Exit
Choose:
```

```
[RECEIVED] From B at 14:32:07: Sector 4 clear, moving to extraction
>>> Node C joined via discovery (192.168.1.42:9003)
[SYSTEM] Node D timed out (Ghost Node removed).
[SYSTEM] C unreachable — queued for delivery when it returns.
```

## How it works

### Joining

```mermaid
flowchart TD
    S[Node starts with port + password] --> K[Derive key: BLAKE2b of password]
    K --> D1[Send encrypted NET_DISCOVER<br/>to Docker subnet broadcast]
    D1 --> W1{NET_WELCOME?}
    W1 -- no --> D2[LAN broadcast]
    D2 --> W2{NET_WELCOME?}
    W2 -- no --> D3[Helper IP, if given]
    D3 --> W3{NET_WELCOME?}
    W1 -- yes --> J[Register every peer in the list<br/>join with assigned letter]
    W2 -- yes --> J
    W3 -- yes --> J
    W3 -- no --> G[Become Genesis Node A<br/>and listen]
    J --> A[Flood NET_ADD so the whole mesh learns about it]
```

A node always runs discovery on startup, even with a saved `nodes.dat`. It trusts only `NET_WELCOME` for who's in the mesh. Each node also has a random ID in `identity.dat`, so it keeps its letter across restarts and IP changes.

### Sending a message

```mermaid
flowchart LR
    M[Message to C] --> F[Fragment ≤198 B]
    F --> H[12-byte header<br/>ttl=7 · msg_id]
    H --> E[Encrypt<br/>nonce + MAC = 40 B]
    E --> FL[Flood to all peers]
    FL --> R{Relay node:<br/>seen before?}
    R -- yes --> X[Drop]
    R -- no, ttl > 1 --> FL2[Relay with ttl − 1]
    FL2 --> C[Node C reassembles<br/>and floods ACK back]
    C --> OK{ACK within 1 s?}
    OK -- no, fewer than 3 tries --> FL
    OK -- no, 3 tries --> Q[Outbox: retry each heartbeat<br/>for up to 5 min]
```

We flood instead of keeping a routing table. Each node relays a packet once and the hop limit (7) stops it going forever, so there's nothing to keep updated as nodes come and go. A ring of the last 256 message IDs stops loops and drops duplicates. It's a plain linear scan, and it hasn't been slow.

Direct messages use stop-and-wait (RDT 3.0): alternating 0/1 sequence numbers, 1 s timeout, 3 tries. The ACK is flooded back the same way. A mutex stops outbox retries and your typed messages sending at once.

### Packets

```
| 24 B nonce | ---------------- encrypted + 16 B Poly1305 MAC ---------------- |
             | ver | ttl | frag_idx | frag_cnt | 8 B msg_id | payload ≤198 B |
```

| Byte | Field | What it's for |
|---|---|---|
| 0 | version | reject other protocol versions |
| 1 | ttl | hops left |
| 2 | frag_index | which fragment (from 0) |
| 3 | frag_count | total fragments |
| 4-11 | msg_id | random, shared by all fragments of a message |

We sized fragments for a LoRa-style 250-byte radio frame, so we can move to radio later:

$$\text{payload} = \underbrace{250}_{\text{MTU}} - \underbrace{12}_{\text{header}} - \underbrace{40}_{\text{nonce + MAC}} = 198 \text{ bytes}$$

### Encryption

```mermaid
flowchart LR
    P[password] --> B[BLAKE2b] --> K[32-byte key<br/>in memory only]
    K --> SB[crypto_secretbox_easy<br/>XSalsa20 + Poly1305]
    N[24-byte random nonce] --> SB
    SB --> OUT[nonce ‖ ciphertext ‖ MAC]
```

This is libsodium. The key is never written to disk, and a tampered packet is silently dropped.

### Heartbeat

Every 5 s each node pings its peers and removes any silent for 15 s. Then it retries up to 4 queued messages. The queue holds 32 messages for up to 5 minutes.

## Limits

- Messages can be up to 16 fragments (about 3 KB).
- A new node has to reach an existing one by broadcast or helper IP.
- 26 nodes at most (A-Z).
- One direct message in flight per sender.
- Old captured packets could be replayed once their ID falls out of the 256-entry cache.
- Relays rebuild the whole message before passing it on.
- If the mesh splits, both halves can hand out the same letter.
- `nodes.dat` isn't written atomically.

Chat history is saved to `chat_history_<Node>.txt`.

## What's next

- ESP32 / LoRa transport
- Relaying fragment by fragment
- Sorting out letters automatically after a split
- Raspberry Pi and Android builds

## Test and files

```bash
make test     # checks the packet framing
```

```
mesh_cli.c          entry point, receiver thread, menu
mesh_backend.c      nodes, send/receive, retries, relay, fragments, outbox, heartbeat
mesh_discovery.c    discovery
mesh_crypto.c       encryption
mesh_frame.c        packet header
test_frame.c        framing test
```
