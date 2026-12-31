# Obfuscation

## 2. Obfuscation — enums live, names die

MDK minify **strips enum member names**. After publish:

- `MainState.Gps` is still a valid **int** in `switch`.
- `MainState.Gps.ToString()` may be `"1"`.
- `Enum.Parse(typeof(MainState), "Gps")` may fail.

**Do**

- Keep real `enum` types for logic and state machines.
- Player / LCD / argument text goes through an explicit label map (`EnumLabels`, or a `switch` on the string).
- Parse commands with `switch (s.Trim().ToUpper()) { case "FIRE": ... }`, never `Enum.Parse` on player input.
- When you add an enum member, add the label and the parse arm in the **same** change.

**Do not**

- Replace enums with magic strings in the machine.
- Print enums with `.ToString()` on LCDs, Echo, Custom Data, or GPS names.

---

