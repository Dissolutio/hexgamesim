# Two-Laptop Network Test: Checklist

Two people, two laptops, about 45 minutes. Each person follows their own column of steps.

- **Laptop A** stays on **home Wi-Fi**.
- **Laptop B** uses the **phone's hotspot**. Turn the phone's own Wi-Fi off so the hotspot uses mobile data.

For anything you time, just tick **seconds**, **over a minute**, or **never**. No stopwatch needed.

**Two rules:**
- The **ticket** (the long code you copy to join) is private. Send it to the other laptop by texting it to yourself, or another private way. Don't put it in screenshots, notes, or chat with Claude.
- If Windows shows a **firewall** pop-up, click **Cancel** and write down that it appeared.

---

## 1. Set up (both laptops)

Do these on **each** laptop, in a terminal, in the `HGSproto` folder.

- [ ] Get the latest code:
  ```
  git checkout dev
  git pull
  ```
- [ ] Both laptops show the same first 7 characters here (write them down):
  ```
  git rev-parse --short HEAD
  ```
  Commit: `________`
- [ ] Install the web app's packages (only needed once):
  ```
  npm --prefix client ci
  ```

**Open terminal window 1, then start the network gateway.** It's the part that talks to the other laptop.

Linux or Mac:
```
export HGS_CONNECTION_LOG_DIR="$HOME/hgs-we3-logs"; mkdir -p "$HGS_CONNECTION_LOG_DIR"
cargo run --locked -p hex_game_orchestrator --features hex_game_network/connection-diagnostics
```

Windows (PowerShell):
```
$env:HGS_CONNECTION_LOG_DIR = "$env:USERPROFILE\hgs-we3-logs"; mkdir $env:HGS_CONNECTION_LOG_DIR -Force
cargo run --locked -p hex_game_orchestrator --features hex_game_network/connection-diagnostics
```

- [ ] Wait until it says **`P2P gateway ready at ws://127.0.0.1:8080`**. The first time can take several minutes. Leave this window open.

**Open terminal window 2 and start the game page:**
```
npm --prefix client run dev -- --host 127.0.0.1
```
On Windows, if `npm` is blocked, type `npm.cmd` instead of `npm`.

- [ ] Open **http://127.0.0.1:1420/** in a browser.
- [ ] Choose **Live Network Mode (WebSocket)**.
- [ ] Open the **Multiplayer Connection Portal** section.

---

## 2. Join the game (do this 3 times)

| Round | Who hosts |
|---|---|
| 1 | Laptop A |
| 2 | Laptop B |
| 3 | Laptop A |

Each round:

1. **Host:** click **Host Match**. Copy the whole code under **Your connection ticket** and send it privately to the other laptop.
2. **Guest:** paste it into **Host connection ticket**, then click **Join Match**.
3. **Guest's screen should say:** "Joined and synchronized with the host".
   **Host's screen should say:** "Peer connected; action-token synchronization is active".

How long until it joined?

| Round | Seconds | Over a minute | Never (gave up after 2 min) | What the screen said if it failed |
|---|---|---|---|---|
| 1 | ☐ | ☐ | ☐ | |
| 2 | ☐ | ☐ | ☐ | |
| 3 | ☐ | ☐ | ☐ | |

**Between rounds:** both people click **Leave Match & Reset Gateway**, then choose **Live Network Mode (WebSocket)** again.

**Stop here if all 3 rounds say "Never".** That's a real result. Go to step 6 and tell Claude.

---

## 3. Play one turn

Do this after round 3, while still joined.

- [ ] The player whose turn it is clicks one of their units, then an empty hex next to it. *(Moves the unit.)*
- [ ] Did the move show up on the other laptop? ☐ seconds ☐ over a minute ☐ never
- [ ] Attack: click a red-highlighted enemy next to your unit.
- [ ] Click **Skip Attack / End Turn**, or the turn control shown.
- [ ] Do both screens show the **same** unit positions, the **same** health numbers, and the **same** player's turn? ☐ yes ☐ no. If no, what was different? `________`

---

## 4. Guest loses connection, then comes back

Stay joined from step 3.

- [ ] **Guest:** in terminal window 1 (the gateway), press **Ctrl+C**. This stops it.
- [ ] **Host:** watch **Peer Status**. How long until it says **(Disconnected)**?
  ☐ seconds ☐ over a minute ☐ never (gave up after 2 min)
- [ ] **Guest:** start the gateway again with the same command from step 1 (press the Up arrow, then Enter). Wait for **P2P gateway ready**. If the page says the session expired, choose **Live Network Mode (WebSocket)** again.
- [ ] **Guest:** paste the **same ticket** again and click **Join Match**. How long until it joined?
  ☐ seconds ☐ over a minute ☐ never (gave up after 2 min)
- [ ] Are the units, health and turn the **same as before the disconnect**? ☐ yes ☐ no. If no, what changed? `________`

---

## 5. Guest leaves on purpose

Join again first if needed (any host).

- [ ] **Guest:** click **Leave Match & Reset Gateway**.
- [ ] **Host:** how long until **Peer Status** says **(Disconnected)**?
  ☐ seconds ☐ over a minute ☐ never (gave up after 2 min)

---

## 6. Finish

- [ ] Press **Ctrl+C** in both terminal windows on both laptops.
- [ ] Delete the ticket from wherever you sent it.
- [ ] Send Claude this page with the boxes ticked, plus anything odd you noticed. Don't include any ticket.
- [ ] Optional: zip the `hgs-we3-logs` folder from each laptop's home folder and keep it. These logs show whether the connection went direct or through a relay, and they contain no tickets or IDs. Claude will tell you if they're needed.

**Anything confusing?** Write down which step and what the screen showed. That's useful too.
