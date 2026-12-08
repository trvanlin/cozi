# cozi

A single-page holiday schedule: which parent has each holiday, in odd and even years.

- Open `index.html` in any browser. No build step and no dependencies.
- Dates (nth-weekday holidays, Easter, the Memorial Day and Labor Day weekends) are calculated for whichever year you pick.
- Link to a specific year with a hash, e.g. `index.html#2027`.
- Works on phones, and follows the device's light/dark setting.

To change the schedule, edit the `H` list near the bottom of `index.html`. `"M"` is Mom, `"D"` is Dad, `"S"` is split 50/50, and `null` means "as it falls".

The schedule starts January 1, 2027. Before then, "Next up" counts from that date.
