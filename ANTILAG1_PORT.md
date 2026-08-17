# Antilag 1 protocol scope

This branch carries only the protocol definitions required by the existing
Antilag 1 implementation: accurate timings, weapon prediction and simple
projectiles.  These capabilities are negotiated independently so older
clients and servers retain their current behaviour.

## Files and wire contract

`src/protocol.h` adds only the negotiated definitions consumed by the client,
server and gamecode series:

- `FTE_PEXT_ACCURATETIMINGS` for precise client time reporting;
- `MVD_PEXT1_WEAPONPREDICTION` for client weapon-state prediction;
- `MVD_PEXT1_SIMPLEPROJECTILE` for lightweight projectile state;
- `MVD_PEXT1_EZCSQC` and `svc_ezcsqc_setup` for native CSQC setup;
- simple-projectile fields in `packet_entities_t`.

Existing protocol values retain their established numbers. No packet, cvar, or
capability unrelated to the Antilag 1 contract is added.
