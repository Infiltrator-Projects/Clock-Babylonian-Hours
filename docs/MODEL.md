# Renaissance Babylonian Hours Clock · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

Renaissance sundials sometimes carried Babylonian hour lines showing equal hours elapsed since sunrise. This reading can be compared across the day without converting into the unequal seasonal units used on other dials. The name describes a gnomonic convention and should be distinguished from ancient cuneiform units.

Use the fixed-event calculation for sunrise. Apply the noon model to each UTC candidate date, select the latest usable event ≤U and subtract it from U. The base hour is fixed. Never rescale the elapsed time by the length of the actual day. Never take elapsed hours modulo 24. An inverse reading needs the particular event date and location as well as the printed units.
