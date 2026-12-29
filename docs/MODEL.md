# Reading the Renaissance Babylonian Hours Clock

The display starts at 00:00 BAB-R at computed sunrise. Hours are ordinary elapsed hours, with 60 minutes per hour and optional seconds. The next sunrise resets the reading. Because consecutive sunrises are not exactly 24 hours apart, the count can briefly reach or exceed 24.

If the calculated sunrise were 06:20, the reading at 09:35 would be 03:15 BAB-R. At the next calculated sunrise the reading returns to 00:00, not at conventional midnight.

## Calculation

Calculate sunrise from the annual equation of time, declination, coordinates and a 0.833-degree horizon correction. Count elapsed equal hours from the most recent valid sunrise. The timer considers the next unit boundary, a new sunrise and expiry of the oldest eligible event.

## Limits

The solar origin is calculated, not directly observed. Invalid coordinates fail and a missing origin produces N/A rather than a fabricated sunrise. Time zones and daylight saving do not change the solar calculation. No universal Renaissance locality or historical instrument is reconstructed. The solar model assumes an idealised sea-level horizon and standard depression. Local terrain and weather are not modelled.

## Background

Renaissance gnomonic traditions included sunrise-origin hour counting, alongside sunset-origin Italian hours. These names refer to distinct historical display conventions.

The model is implemented in [clock.hpp](../src/clock.hpp) and checked separately in [reference.hpp](../tests/reference.hpp).
