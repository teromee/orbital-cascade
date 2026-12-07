# Orbital Cascade: A Memory Hierarchy for Earth–Moon AI

![Concept art of three orbital data tiers above Earth](cover.jpg)

**Status: civilian systems design study.** No flight hardware or performance advantage is claimed.

A science spacecraft shouldn’t have to choose between sending every raw byte home and deciding in isolation which observations matter. I wanted to sketch a third option: keep live work close to the sensor, give useful history a longer home, and let Earth decide what ultimately goes into training. The point isn’t to move a data center into space. It’s to test whether compute upstream of a limited downlink helps more valuable data get home.

```mermaid
flowchart LR
 S[Science instruments] --> T1[T1 Hot: live inference]
 T1 --> T2[T2 Warm: medium-term context]
 T2 --> T3[T3 Cold: oldest useful context]
 T3 -. selected records .-> T2
 T2 -. package with provenance .-> T1
 T1 -->|Store and forward| E[Earth: validate and train]
 L[Optional Earth-Moon L1 relay] -. contact-window route .-> T1
 E -. reviewed model releases .-> T1
```

The tiers are logically separate, even if two start on one spacecraft. T1 handles immediate inference and selection. T2 stores intermediate histories and indexes. T3 keeps the oldest useful context, returning selected records through the other tiers when needed. Earth verifies integrity and provenance, evaluates data quality, and runs final training and evaluation. A checksum says a bundle arrived intact, not that it is scientifically sound.

An attention KV cache is internal state tied to a particular model and token sequence. Do not treat it as training data. Preserve derived products with traceable transformations and a representative raw sample of rejected observations, so a filter does not conceal its own blind spots.

## Treat the network as intermittent

Contact windows and finite storage make synchronous fleet inference a poor first target. Use bounded queues and store-and-forward delivery. [NASA’s Delay/Disruption Tolerant Networking overview](https://www.nasa.gov/communicating-with-missions/delay-disruption-tolerant-networking/) explains the underlying approach. L1 relay or batch processing is optional, not a dependency. The first ground prototype needs neither an L1 node nor a live crosslink.

## Thermal design sets a workload limit

A deployable panel concept uses hinged segments, pumped coolant, integrated channels, and a high-emissivity finish. A flat panel is the control. A shallow texture increases geometric area but neighboring facets exchange radiation; the extra area is not a heat rejection multiplier. Compare equal footprint, coolant temperature and absorbed loading, and account for pumping, leakage and deployment. [NASA spacecraft thermal systems overview](https://www.nasa.gov/smallsat-institute/sst-soa/thermal-control/).

For scale, a uniform 320 K surface at emissivity 0.9 with an unobstructed cold view and no absorbed heat emits about 535 W/m² of emitting surface. At 10 kW, that is about 19 m² of emitting surface in this idealized case, not a flight estimate. Earth infrared, albedo, attitude and temperature gradients alter the actual balance. The [lunar radiator companion](lunar-radiator.md) tests a different surface environment.

## What would make the tiers worth keeping?

Replay the same instrument data and contact windows under raw store-and-forward, single-tier filtering and buffering, and the three-tier policy. Compare useful observations received on time, rare-event recall, bytes and energy per useful observation, and p95 delivery age. Simulate missed contacts, buffer saturation, accelerator resets, and stale model releases. Keep the added complexity only if it improves useful delivery at the same resource budget without materially losing rare events.
