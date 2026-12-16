# Technical architecture

![Conceptual cinema network: central Show Library and seven peer auditoriums share a theater network with the replacement Show Store, which connects functionally to the playback, projection, audio and automation equipment in the affected auditorium](../diagrams/network-marquee-topology.svg)

This is a conceptual diagram of service dependencies, not a wiring map or verified physical topology. The external drive was a temporary content source. The central library was the normal source for content transfer into internal storage. Theater-side communication and auditorium-side device integration were separate recovery goals.

| Dependency | Recovery purpose | Observed result |
| --- | --- | --- |
| Theater network interfaces and static IPv4 settings | Restore reachability and content distribution | Central library and seven peer auditoriums reachable, per firsthand account |
| NTP configuration | Reapply the environment's configured time source | Settings reentered; independent synchronization measurement not available |
| Local playback, projector, and audio processing | Run the scheduled feature | External-drive playback with manual operation for the first two screenings |
| Playlist and automation interface | Restore automated audio, lighting and masking cues | Normal automation at the evening screening |

If address examples are needed, use documentation-only values such as `192.0.2.10` and `198.51.100.10`. These examples are fictional and do not represent historical site assignments. The original configuration and exact operating system are withheld or unverified, respectively.
