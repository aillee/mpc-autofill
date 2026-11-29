# Changelog

## Unreleased

- Order XML accepts an optional `<finish>` element. `none` leaves the MakePlayingCards print type on full colour, `holographic` selects `EF_055` (`Holographic (front)`), `shards` selects `EF_580` (`Holographic silver foil shards (front)`), and `fireball` selects `EF_736` (`Fireball holographic foil (front)`). Other `EF_` codes are passed through to the same dropdown. `<foil>true</foil>` and `<foil>false</foil>` are unchanged when `<finish>` is omitted. A present `<finish>` overrides `<foil>`. Orders with different finishes are not combined. `--no-combine-orders` still keeps every file separate.
- The sign-in check matches a logout link that contains `logout.aspx`, not only an exact absolute href. Chrome can be pointed at an existing profile with `MPC_AUTOFILL_CHROME_PROFILE`. `--binary-location` now accepts a browser executable path, not only a directory.
