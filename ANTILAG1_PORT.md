# Antilag 1 protocol scope

This branch carries only the protocol definitions required by the existing
Antilag 1 implementation: accurate timings, weapon prediction and simple
projectiles.  These capabilities are negotiated independently so older
clients and servers retain their current behaviour.

Player spray decals are intentionally excluded.  `MVD_PEXT1_SPRAYS` is a
separate extension bit and must not be introduced by this Antilag 1 series.
Any future spray proposal must be an independent, optional protocol change.
