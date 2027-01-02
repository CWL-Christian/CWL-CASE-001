![CWL-CASE-001: Digital Cinema Infrastructure Recovery, June 8, 2024](assets/network-marquee-banner.svg)

# Digital Cinema Infrastructure Recovery

**CWL-CASE-001 · Christian Wood · June 8, 2024**

| Environment | Role | Outcome |
| --- | --- | --- |
| Eight-auditorium commercial cinema | General Manager and on-site technical recovery lead | 3 of 3 screenings in the affected auditorium maintained; normal automation restored the same day |

When the Dolby DSS100 Show Store serving one auditorium failed before opening, the projector technician helped me identify a compatible spare and later supplied the site-specific network settings. I handled the rack swap and on-site configuration. I kept the first two screenings on schedule by playing from the feature's distribution drive and operating the auditorium cues manually. By the evening screening, content was back on internal storage, the playlist had been rebuilt, and normal automation was working again.

The outage followed a reported storm-related interruption. The exact cause was not established. Screening times and outcomes are from my firsthand account; a private photo timestamp independently anchors configuration activity at 4:34 PM local time.

![Dolby DSS100 Show Store front panel, showing the drive bays and status indicators](assets/dss100-front.webp)

*The Show Store held the feature and ran the playlist. This [equipment photo](docs/evidence-register.md) shows the hardware, not the cause of the failure.*

## Read the case study

- [Incident report](docs/incident-report.md): the failure, recovery decisions, and outcome.
- [Recovery timeline](docs/recovery-timeline.md): what happened when, and how each milestone is supported.
- [Technical architecture](docs/technical-architecture.md) and [equipment inventory](docs/equipment-inventory.md): functional relationships and equipment roles.
- [Lessons learned](docs/lessons-learned.md): how I would improve readiness and verify a future recovery.
- [Evidence register](docs/evidence-register.md): what the evidence supports and what is withheld.

![Five recovery stages: replace hardware, maintain screenings manually, rejoin the network, recover content and rebuild the playlist, then restore automation](diagrams/network-marquee-workflow.svg)

## Inside the projection booth

![Dolby CP650 above a DSP100 Show Player displaying “Searching for Show Store”](assets/playback-rack.png)

**Playback rack.** The blue display on the DSP100 reads “Searching for Show Store.” The player and the Show Store were separate units. I replaced the DSS100, not the player. The message shows what the player was looking for, not why the server failed.

![Side of the Barco cinema projector with Flat and Scope presets above the input connections](assets/barco-projector.png)

**Barco projector.** The side panel shows the Flat and Scope presets, with the input connections below. The projector stayed in place. I configured the replacement server to work with it.

The [equipment inventory](docs/equipment-inventory.md) explains each component’s role. These photographs show the hardware, not the timing of the recovery.

## Website integration

[Read the Workshop field note](https://christianwoodlabs.com/projects/cinema-recovery/) · [christianwoodlabs.com](https://christianwoodlabs.com)

[metadata.json](metadata.json) is the machine-readable summary. GitHub is the canonical source. A future site build can read the approved metadata, Markdown, and relative assets from a reviewed commit or tag. Only publication-approved revisions should feed the public site; nothing in this repository deploys a site automatically.

CWL-CASE-001 is a Christian Wood Labs portfolio identifier, not an employer incident number. This independent case study is not sponsored or endorsed by the cinema.

*Christian Wood Labs · Build. Learn. Repurpose. Preserve.*
