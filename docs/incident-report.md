# Incident report

**Incident:** June 8, 2024 · **Status:** Resolved · **Scope:** One auditorium at an eight-auditorium commercial cinema

## Failure and operational constraints

I discovered the failed Dolby DSS100 Show Store during opening preparations. A recent storm and an apparent interruption were reported; the server did not return to operation with the rest of the equipment. Hardware age and the reported interruption were possible factors. No component-level or electrical diagnosis was confirmed.

The compatible spare started, but it had no site-specific configuration or locally stored show content. It could not initially communicate with the central Show Library or its peer auditoriums. Scheduled screenings and my General Manager responsibilities continued throughout recovery.

## 1. Replace the failed hardware

The remote projector technician helped me identify a compatible replacement. I removed the failed rack-mounted Show Store and installed the replacement on site without another technician physically present.

## 2. Keep the auditorium open

I loaded the authorized feature playback keys and played the feature from its external distribution hard drive. I handled playback initiation, cinema audio, lighting, screen masking, and end-of-show cues manually. The 1:00 PM screening started on schedule; the 4:00 PM screening also used manual operation.

## 3. Rejoin the cinema network

The projector technician supplied the site-specific network values. I used Dolby’s CD-based text-mode configuration utility to set the Show Manager role, the auditorium identity, and the auditorium/theater network interfaces. I entered static IPv4 addressing, subnet masks, the default gateway, and NTP settings, and configured the audio processor, automation interface, and projector. I applied the required network overrides and reviewed the settings before applying them. The exact underlying operating system is unverified.

Once the replacement was reintegrated, it could communicate with the central Show Library and the other seven auditoriums. The public account does not pin the completion of network work to an exact minute.

## 4. Recover content and rebuild the show

With the network path available, I transferred the feature and supporting clips into internal storage and rebuilt the show playlist with its auditorium cues. The afternoon screening continued in manual mode while I worked on normal playback.

## 5. Restore automation

After the afternoon screening, I completed the remaining manual cues and transitioned back to normal operation. The 7:00 PM screening used automated playback, audio, lighting, and masking. The affected auditorium maintained all three scheduled screenings.

See the [timeline](recovery-timeline.md) for timestamps and the [evidence register](evidence-register.md) for the limits of the record.
