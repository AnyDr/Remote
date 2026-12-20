# Remote — the first touchscreen controller

## December 2025 · From one screen to multiple lamps

We started from a working ESP32-S3 touch remote (c8d8abd). The difficult part of adding a second lamp was deciding which information each screen could safely share. We moved the overlay into its own component and gave HoneyComb a screen of its own.

### ERR-001 — Two definitions of the same UI type

Moving code into components left a duplicate definition of j_label_cfg_t. We removed the local copy and used the one in ui_core (42ec967). The HoneyComb screen checkpoint later recorded a successful build and flash (470352c). That says little about what happened when switching screens.

### ERR-002 — The screen could read the wrong lamp

The routing still relied on shared state. We gave HoneyComb its own record (4748d18), then kept the arcs and lower window modes with each device (df596c7). The useful regression check is to set different values on two lamps, switch back and forth and check both displays. No separate result for that check was recovered.

## January 2026 · Waiting for the other end

We brought up the ESP-NOW link and logged command acknowledgements (4b0ca9e). This exposed a separate question for the interface. What should the operator see while device data is still on its way?

### ERR-003 — An empty animation panel looked like a dead screen

Opening the overlay before the effects list was ready could leave a black screen. We added a local fallback list (6e94e65). The change reached the stable merge (9918c67). A delayed-response test would tell us whether the live list takes over correctly. That result is still missing.

## December 2026 · Looking back

### DEC-001 — Start the successor from its requirements

The first remote gave us working screens and a radio link. We decided to keep those as references and reconsider the whole interaction before carrying code into [RVH 2.0](https://github.com/AnyDr/Remote-Visual-Hab-2.0). In particular, a screen needs a useful state before the device has replied.

---

The initial review on 20 December 2026 covers the evidence available so far. Earlier costs and hours remain incomplete.
