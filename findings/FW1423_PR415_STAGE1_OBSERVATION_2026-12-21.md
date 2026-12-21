# PS5 14.23: PR #415-inspired stage-one observations

**Status:** Two stage-one runs plus a separate no-getter control; unconfirmed anomaly. This note does not report a confirmed vulnerability or a working 14.23 exploit.

On 21 December 2026, a manual, one-click diagnostic completed in the PS5 14.23 User's Guide. The page adapted the preparation and first FontFace/Canvas getter sequence from [PR #415](https://github.com/ZigZagBoi1/V14.00-v14.23-Research/pull/415)'s [14.20 `fontranges-entry.js`](https://github.com/Unkown607/PS5-14.10-Research/blob/842f5a761c2e32b5164f443e66603834723cf394/payloads/14.20-full/src/webkit/fontranges-entry.js), pinned to commit `842f5a761c2e32b5164f443e66603834723cf394`. It stopped after its first scheduled string scan; it did not run the PR's later stages. The served diagnostic page had SHA-256 `10C9C02F071D9D2399AF83765D8029305D0A7C741A3AF8EB7B8BDCC9B0A7FA7E`.

The diagnostic prepared 256 small Canvas contexts and three empty `FontFaceSet` objects. Its temporary `FontFace.prototype.then` getter was called once. That getter made five small Canvas measurements and created 400 JavaScript strings, each intended to contain 824 zero code units. At the scheduled scan about 100 ms later, the page reported:

| Measure | Reported result |
| --- | ---: |
| Strings examined | 400 |
| Strings with an unexpected length | 0 |
| Strings with at least one nonzero code unit | 1 |
| Unreadable entries | 0 |

The page reached `DONE` with its observation-only `OWNED_STRING_CHANGE_CANDIDATE` label. The content counter increments once per string, so `1` means **one of the 400 strings had at least one nonzero code unit when scanned**. It does not identify a byte value, string index, offset, or pointer. The page did **not** record an immediate baseline after allocation, so this is a comparison against the intended zero-filled content, not a measured before-and-after change.

On the same 14.23 PS5, a distinct one-run [no-getter string-scan control](../probes/fw1423/pr415-string-scan-control.html) examined 400 zero-filled strings immediately after creation and again after 100 ms. Both scans reported zero length, content, and non-string mismatches; the control reached `DONE` with `CONTROL_OK`. This narrows a generic scanner or string-construction artifact in the control setup. It does not reproduce the FontFace getter path or confirm that the stage-one observation is a browser vulnerability or usable exploit.

A separate one-shot [timing comparison](../probes/fw1423/pr415-stage1-timing-comparison.html) on the same 14.23 PS5 added scans inside the getter immediately after string creation, after the outer Canvas measurement, and at the scheduled 100 ms callback. Nyck closed and reopened User's Guide for this run without a full PS5 restart. The getter baseline reported `n=400 l=0 c=0 u=0`. Both later scans reported `n=400 l=0 c=1 u=0`, with the first nonzero code unit at zero-based string index `16`, code-unit offset `68`; one string was newly affected relative to the getter baseline. The page reached `DONE` with `OWNED_STRING_MISMATCH`. The served page's SHA-256 was `558D6F650005EB6161CB003A86346754EF04D389E8F207F98268C0A339362D96`. A numbered local host capture and console photo are retained privately with this result.

Offset `68` coincides with the first field position in PR #415's stage-one scan (`68 + 104 * b`, for `b = 0..7`). The 14.23 page recorded neither the nonzero code unit's value nor PR #415's companion `lo`, `hi`, `cap`, and `sz` fields, and it did not evaluate that PR's pointer-pattern gate. This positional coincidence does **not** verify a pointer, a leak, or the PR's stage-two preconditions.

The second run provides a page-reported before-and-after difference, but its extra scan inside the getter changes timing and may change memory layout. All three scans used the same JavaScript reader, and their on-screen lines and host beacons reflect that same measurement. The earlier stage-one run did not record an index or offset, so its affected location cannot be compared. Both pages read only their strings' original 824 code units. The results provide no verified pointer leak, arbitrary memory read/write, native call, kernel read/write, or validated 14.23 offset. A separate reproduction and tighter controls are needed before assigning a browser memory-safety cause.
