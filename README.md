# Subnet Calculator

IPv4 subnet calculator with subnet splitting and VLSM planning. Everything runs in the browser: no backend, no build step, no data leaves the page.

**Live:** https://hazemsaleh98.github.io/subnet-calculator/

## What it does

- **Calculate** — network address, broadcast, subnet mask, wildcard mask, first and last usable host, usable host count, host bits, address class and the RFC 1918 scope of the address. `/31` (point-to-point, RFC 3021) and `/32` (single host route) are handled correctly.
- **Split** — divide a block into equal subnets at any longer prefix and list every network, mask, broadcast and host range. CSV export for the full list.
- **VLSM plan** — enter the host count each subnet needs; the planner sorts the requirements largest first, sizes each subnet to the next power of two, aligns every block and allocates inside the base block. It reports how much of the block is used and what is left, and refuses a plan that does not fit.

## Notes

- 32-bit unsigned arithmetic in plain JavaScript, no libraries.
- Input is validated as you type; the address is highlighted in binary with the network/host boundary marked.
- CSV export for split and VLSM results.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.
