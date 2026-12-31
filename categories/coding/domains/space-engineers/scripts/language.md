# Script language and done criteria

Use this on every Lunatricky in-game script. Blueprint Organizer has its own policy under [`../../../../../projects/se-app-blueprint-organizer/`](../../../../../projects/se-app-blueprint-organizer/README.md).

Language: **C# 6** (MDK / PB). No C# 7+ tuples, out-var in `if`, pattern matching, `default` literal as a style, local functions, `async`.

The programmable block does not include `System.Globalization`. Do not use `CultureInfo`, `NumberStyles`, or any other type from that namespace. Parse with `int.TryParse(text, out value)` and `double.TryParse(text, out value)`. Number text on the wire (GPS, IGC, Storage) uses `.` as the decimal separator. Write with `d.ToString("R").Replace(',', '.')` and parse by mapping `.` and `,` to the current decimal separator before `double.TryParse`.

## 1. What "done" means

- Compiles under MDK and runs after **minify / obfuscate**.
- Instruction count stays reasonable on `Update1` / `Update10` / `Update100` as the script already uses.
- Behavior does not change unless the task prompt says so.
- No new framework, shared kit, or interface pile unless the task prompt says so.

---

