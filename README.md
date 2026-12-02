# Hardware Refurbishment: Repurposing a 2013 ASUS Desktop as a 24/7 Home Lab Server

**Daniel Fernandez** · Aspiring Systems Administrator · [dferntech.com](https://dferntech.com) · [dfernandez.tech@gmail.com](mailto:dfernandez.tech@gmail.com) · [github.com/dfernandez1185](https://github.com/dfernandez1185)

**Project type:** Personal project (home lab) · **Date:** November 2026 · **Duration:** About 3.5 hours, single session · **Role:** Sole technician: planning, service, testing, documentation · **Status:** Hardware complete · OS install next

| | |
|---|---|
| **Objective** | Restore a dust-clogged, end-of-life desktop and prepare it to run 24/7 as the primary server in my home lab. |
| **Outcome** | Full teardown, deep clean, and CPU repaste. Discrete GPU removed and BIOS configured for unattended operation. The system passed POST, idles at **30 °C**, and passed all network tests. |
| **Skills** | Hardware service · thermal management · ESD safety · BIOS/UEFI configuration · boot troubleshooting · network verification · documentation |

![Before: dust-packed cooler](images/04-02-close-up-of-the-dust-packed-cpu-cooler.jpg)

## Background
My dad's ASUS M11AD desktop (2013) had sat unused for years. The CPU cooler, case fan, and power supply were packed with dust, and the factory thermal paste was about 13 years old. I chose to rebuild it as the always-on main server for my home lab instead of buying new hardware.

## Requirements
- Run 24/7, cool and quiet, with minimal power draw
- Power back on automatically after an outage
- Support virtualization for practice labs
- Keep a backup network path (Wi-Fi) in addition to Ethernet
- Confirm the existing drive held no personal data before it is wiped

## Environment
| Component | Detail |
|---|---|
| System | ASUS M11AD (factory config i7-4770S / 8GB / 1TB) |
| Motherboard | ASUS H81M-A (LGA1150, 2× DDR3 slots), BIOS 0302 |
| CPU | Intel Core i7-4770S, 3.1 GHz, 4C/8T, Intel HD 4600 graphics |
| RAM | 1× ADATA 8GB DDR3L-1600 (PC3L-12800, 2Rx8), 1 slot free |
| Storage | WD Blue 1TB HDD (WD10EZEX) + ASUS DVD drive |
| PSU | AcBel 350W (HBA008-ZA1GT) |
| GPU | AMD Radeon HD 8570 2GB DDR3 (removed) |
| Network | Onboard Realtek Gigabit Ethernet + ASUS PCE-N15 802.11n Wi-Fi card |
| Original OS | Windows 7 Professional (to be replaced) |

## Tools & materials
| Item | Purpose | Cost |
|---|---|---|
| Anti-static wrist strap | ESD protection, clipped to the chassis | Owned |
| Precision driver kit + Phillips screwdriver | Disassembly | Owned |
| Compartment screw organizer | Track fasteners by step | Owned |
| WOLFBOX MF60 electric air blower | Dust removal | $29.99 |
| 91% isopropyl alcohol | Remove old paste and grime | Purchased |
| Arctic MX-4 thermal paste | CPU repaste | $8.99 |

## Safety & data handling
- Unplugged the system and drained residual power before opening the case.
- Wore an anti-static wrist strap clipped to the chassis for all internal work.
- Confirmed the hard drive held no personal files before marking it for wipe.
- Kept the end-of-life Windows 7 install offline except for a brief connectivity test, with no browsing or logins.
- Blurred serial numbers, MAC-derived addresses, and personal names in all published photos.

## Procedure
1. **Documented the initial condition:** exterior, dust in the vents, and a baseline BIOS check of the installed hardware (Fig. 1–2).
2. **Prepared an ESD-safe workspace,** removed the side panel, and photographed every connection before disconnecting anything (Fig. 3).
3. **Removed all components:** GPU, Wi-Fi card, hard drive, and RAM, recording each model for my device inventory.
4. **Removed the motherboard** from its standoffs for full access to the board and case.
5. **Removed the CPU cooler** by releasing its four Intel push-pins (Fig. 4).
6. **Cleaned every component** and the case with an electric air blower, holding fan blades still, and 91% isopropyl for stubborn grime.
7. **Repasted the CPU.** Because the dust was so heavy, I removed the CPU to clean it, the socket area, and the cooler base thoroughly. I inspected the socket for bent pins, reseated the CPU, and applied a pea-sized dot of MX-4 (Fig. 5–6).
8. **Reassembled:** mounted the board on its standoffs, seated the cooler pins in an X pattern, and reconnected every cable using my photos. The discrete GPU stayed out (Fig. 7).
9. **Powered on and verified** POST and the BIOS, configured the BIOS for server use, resolved a boot error, and tested the network (Fig. 8–10).

<table>
<tr><td align="center" valign="top"><img src="images/01-01-the-tower-as-received.jpg" height="170"><br><sub>Fig. 1 — Tower as received</sub></td><td align="center" valign="top"><img src="images/04-02-close-up-of-the-dust-packed-cpu-cooler.jpg" height="170"><br><sub>Fig. 2 — Dust-packed CPU cooler</sub></td><td align="center" valign="top"><img src="images/02-01-workspace--side-panel-off--esd-strap--sc.jpg" height="170"><br><sub>Fig. 3 — ESD-safe workspace</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/05-03-cooler-off--dried-13-year-old-thermal-pa.jpg" height="170"><br><sub>Fig. 4 — Cooler removed: dried paste</sub></td><td align="center" valign="top"><img src="images/07-02-empty-lga1150-socket--inspected-for-bent.jpg" height="170"><br><sub>Fig. 5 — Socket inspected for bent pins</sub></td><td align="center" valign="top"><img src="images/07-04-pea-sized-dot-of-arctic-mx-4.jpg" height="170"><br><sub>Fig. 6 — MX-4 applied</sub></td></tr>
<tr><td align="center" valign="top"><img src="images/08-01-board--cooler--and-cables-back-in-place.jpg" height="170"><br><sub>Fig. 7 — Reassembled, GPU removed</sub></td><td align="center" valign="top"><img src="images/09-02-bios--30--c-idle--both-fans-reporting.jpg" height="170"><br><sub>Fig. 8 — 30 °C idle in BIOS</sub></td><td align="center" valign="top"><img src="images/09-03-bios-changes--vt-x-on--auto-power-on-aft.jpg" height="170"><br><sub>Fig. 9 — Server BIOS settings</sub></td></tr>
</table>

Full step-by-step photo log: [docs/photo-log.md](docs/photo-log.md)

## Troubleshooting log
| Symptom | Cause | Resolution |
|---|---|---|
| Cooler wouldn't release after turning the pins | Intel push-pins need a turn *and* a pull | Turned each pin counterclockwise, pulled the black pin up, then lifted the cooler |
| “New CPU installed” at first boot | Expected after reseating a CPU | Entered setup and confirmed the CPU was detected correctly |
| “BIOS settings do not fully support the boot device” | Boot settings reset; the factory Windows install boots in legacy mode | Enabled CSM and set storage boot to Legacy |
| AMD HydraVision error at login | Leftover utility after the GPU was removed | Harmless; Windows will be replaced by Ubuntu Server |
| No home Wi-Fi at the test location | Out of range of the home router | Tested the Wi-Fi card on a phone hotspot instead |

## Configuration changes (BIOS)
| Setting | Value | Purpose |
|---|---|---|
| Intel VT-x | Enabled | Host VMs for practice labs |
| Restore on AC Power Loss | Power On | Recover automatically after outages |
| CSM (legacy boot) | Enabled (temporary) | Boot the old Windows install for testing; switch to UEFI for Ubuntu |

## Verification & results
| Test | Method | Result | Status |
|---|---|---|---|
| POST / hardware detection | BIOS | CPU, 8GB DDR3-1600, 1TB HDD, optical drive detected | Pass |
| Idle CPU temperature | BIOS hardware monitor | 30 °C (86 °F) | Pass |
| Fans | BIOS hardware monitor | CPU 1490 RPM · chassis 1331 RPM | Pass |
| Integrated video | HDMI output | Display working with GPU removed | Pass |
| Network adapters | Device Manager | Wi-Fi + Gigabit Ethernet, no driver errors | Pass |
| IP assignment | ipconfig | Valid IPv4 address via DHCP | Pass |
| Internet connectivity | ping 8.8.8.8 | 4/4 replies, 0% loss, 22 ms average | Pass |
| Temperature under sustained load | Stress test | Scheduled after the Ubuntu install | Pending |

![Fig. 10: ping test](images/09-09-ping-8-8-8-8--4-4-replies--0--loss.jpg)  
<sub>Fig. 10 - Connectivity test over the Wi-Fi card</sub>

## Design decisions
- **Removed the discrete GPU.** A headless server doesn't need one. Integrated graphics means less heat, lower power draw, and one fewer part to fail.
- **Full teardown instead of a quick clean.** The dust was heavy enough that cleaning around installed parts would have left buildup in the socket area and heatsink.
- **Ethernet primary, Wi-Fi as backup.** Wired is more stable for an always-on server; the Wi-Fi card stays installed as a fallback path.
- **Kept the old OS offline.** Windows 7 has had no security updates since January 2020, so I used it only to verify the hardware.

## Lessons learned
- Photographing every connection before unplugging it made reassembly fast and error-free.
- Intel push-pin coolers release with a turn plus a pull. Knowing the mechanism avoids forcing the board.
- Mounting the board on its standoffs before seating the cooler gives even support when pressing in the pins.

## Next steps
- [ ] Install the 500GB SSD and Ubuntu Server (switch the BIOS back to UEFI)
- [ ] Run a stress test to confirm temperatures under sustained load
- [ ] Wipe the 1TB HDD and repurpose it as bulk storage
- [ ] Add a second 8GB DDR3L module (16GB dual-channel)
- [ ] Connect by Ethernet and join my Tailscale network

## Skills & certification objectives
| Exam | Objectives practiced |
|---|---|
| CompTIA A+ Core 1 (220-1201) | 3.0 Hardware · 5.0 Hardware and Network Troubleshooting |
| CompTIA A+ Core 2 (220-1202) | 4.0 Operational Procedures (ESD safety, documentation) |
| CompTIA Network+ | Network troubleshooting: addressing and connectivity testing |
| CompTIA Security+ | End-of-life systems risk, data handling before reuse |

---
*Documentation: [PDF version](docs/hardware-refurb-asus-tower.pdf) · Last updated December 2026*
