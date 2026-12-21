# PS5 14.23: one PR #415-inspired stage-one observation

**Status:** Single run; unconfirmed anomaly. This note does not report a confirmed vulnerability or a working 14.23 exploit.

On 21 December 2026, a manual, one-click diagnostic completed in the PS5 14.23 User's Guide. The page adapted the preparation and first FontFace/Canvas getter sequence from [PR #415](https://github.com/ZigZagBoi1/V14.00-v14.23-Research/pull/415)'s [14.20 `fontranges-entry.js`](https://github.com/Unkown607/PS5-14.10-Research/blob/842f5a761c2e32b5164f443e66603834723cf394/payloads/14.20-full/src/webkit/fontranges-entry.js), pinned to commit `842f5a761c2e32b5164f443e66603834723cf394`. It stopped after its first scheduled string scan; it did not run the PR's later stages. The served diagnostic page had SHA-256 `10C9C02F071D9D2399AF83765D8029305D0A7C741A3AF8EB7B8BDCC9B0A7FA7E`.

The diagnostic prepared 256 small Canvas contexts and three empty `FontFaceSet` objects. Its temporary `FontFace.prototype.then` getter was called once. That getter made five small Canvas measurements and created 400 JavaScript strings, each intended to contain 824 zero code units. At the scheduled scan about 100 ms later, the page reported:

| Measure | Reported result |
| --- | ---: |
| Strings examined | 400 |
| Strings with an unexpected length | 0 |
| Strings with at least one nonzero code unit | 1 |
| Unreadable entries | 0 |

The page reached `DONE` with its observation-only `OWNED_STRING_CHANGE_CANDIDATE` label. The content counter increments once per string, so `1` means **one of the 400 strings had at least one nonzero code unit when scanned**. It does not identify a byte value, string index, offset, or pointer. The page did **not** record an immediate baseline after allocation, so this is a comparison against the intended zero-filled content, not a measured before-and-after change.

This diagnostic examined only the strings' original 824 code units. It did not reproduce PR #415's fixed-position pointer-signature check. The run therefore provides no verified pointer leak, arbitrary memory read/write, native call, kernel read/write, or validated 14.23 offset. One run without an immediate baseline and an independent no-getter control cannot distinguish a browser memory effect from a construction, read, timing, or instrumentation artifact. A controlled repeat and a separate scan-only control are needed before drawing a stronger conclusion.
