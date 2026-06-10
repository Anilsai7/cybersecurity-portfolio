# Screenshots

Add your Wireshark screenshots here after completing the lab.

## Required Screenshots

| Filename | What to Capture |
|---|---|
| `01-dns-filter.png` | Wireshark with `dns` filter applied — showing DNS query and response for neverssl.com |
| `02-tcp-handshake.png` | Wireshark with `tcp.flags.syn==1 && tcp.flags.ack==0` filter — showing the SYN packet |
| `03-http-get.png` | Wireshark with `http` filter — showing the HTTP GET request with headers expanded |

## How to Take Good Screenshots

1. Expand the protocol tree in the bottom-left panel to show full packet details
2. Make sure the filter bar is visible so the filter you used is shown
3. Highlight the packet you are documenting
4. Use Snipping Tool (Windows), Screenshot (Mac), or `scrot` (Linux)
5. Crop to show the Wireshark window — no need to include your taskbar or desktop

## Naming Convention

Use the exact filenames above. This keeps the lab report links working correctly.
