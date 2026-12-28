
# 🩸 BloodCore

**A general-purpose utility library for the BLOOD programming language.**

BloodCore is an open-source utility library designed to make everyday development in BLOOD simpler and more convenient.

It provides reusable modules and helper functions that reduce repetitive code, simplify common programming tasks, and extend the standard development experience.

The goal is to build a practical collection of utilities that developers can easily integrate into their BLOOD projects.

## Features

BloodCore currently provides several utility modules:

| Module | Description |
|---|---|
| `io` | Input and output utilities. |
| `strings` | String manipulation utilities. |
| `math` | Mathematical operations and helpers. |
| `convert` | Type conversion utilities. |

More modules and functionality will be introduced as the library evolves.

## Installation

Add BloodCore to your project using the BLOOD package manager:

=======
# BloodCore

**A general-purpose utility library for the BLOOD programming language.**

BloodCore makes everyday string, number conversion, math and terminal interaction easier with small, predictable functions built on the BLOOD standard library.

## Features

| Module | Description |
|---|---|
| `bldc.string` | Unicode case conversion, reversal, validation and number conversions. |
| `bldc.convert` | Checked text, integer, float and boolean conversions. |
| `bldc.math` | Beginner-friendly arithmetic, integer helpers and interpolation. |
| `bldc.io` | Simple terminal output and prompted input helpers. |

## Installation

>>>>>>> 0116f45 (Add math, convert and string module and add fn io)
```bash
blood pkg add https://github.com/rachedi-v3x/bloodcore.git --tag v0.1.1 --name bldc
blood pkg lock
```


This installs BloodCore under the dependency namespace `bldc`.

## Usage

BloodCore uses `bldc` as its root namespace.

Each module can be accessed through its corresponding namespace:

```blood
bldc.io.some_function()
bldc.strings.some_function()
bldc.math.some_function()
bldc.convert.some_function()
```

For example, to use an I/O utility:

```blood
bldc.io.some_function()
```

Replace `some_function()` with an available function from the corresponding module.

## Capabilities

Some BloodCore modules require specific capabilities provided by the BLOOD language.

For example, I/O operations may require the `Stdio` capability.

To grant a dependency the required capability, configure it in your project's `package.blood` file:

```blood
caps: [.Stdio]
```

**Important:** Only grant the capabilities required by the functionality you use.

## Requirements

- [BLOOD](https://blood.tools/) v0.0.23 or compatible.
- BLOOD package manager.

## Development

BloodCore is an evolving open-source project.

Its modular structure is designed to make adding new utilities and extending existing functionality straightforward.

Contributions, suggestions, bug reports, and ideas for new modules are welcome.
=======
Grant the capabilities the functions you use need in your `package.blood`:

```blood
deps: [
    Dep { name: "bldc", source: .Git { url: "https://github.com/rachedi-v3x/bloodcore.git", tag: "v0.1.1" }, caps: [.Stdio, .Tty] }
]
```

`.Stdio` covers all `bldc.io` functions; `.Tty` is only needed for `bldc.io.password`. Grant only what you use.

## `bldc.string`

| Function | Result |
|---|---|
| `to_uppercase(s)` / `to_lowercase(s)` | Unicode uppercase / lowercase text. |
| `reverse(s)` | Reversed text (Unicode scalar-safe). |
| `is_numeric(s)` | Non-empty, ASCII digits only (`"42"` yes, `"-1"` no). |
| `is_alphabetic(s)` / `is_alphanumeric(s)` | Non-empty Unicode letters / letters and numbers. |
| `to_u64(s)` / `to_i64(s)` / `to_f64(s)` | `Option<T>` from decimal text; `.None` on invalid input. |
| `from_u64(n)` / `from_i64(n)` / `from_f64(n)` | Decimal text from a number. |

Everything else is already a convenient method in `std.text`: `s.len()`, `s.is_empty()`, `s.trim()`, `s.trim_start()`, `s.trim_end()`, `s.contains(x)`, `s.starts_with(x)`, `s.ends_with(x)`, `s.replace(a, b)`, `s.split(sep)`, `std.text.join(parts, sep)`, `std.text.repeat(s, n)`.

```blood
let name: str = bldc.string.to_uppercase("  café  ".trim())
let back: str = bldc.string.reverse(name)
let count: Option<u64> = bldc.string.to_u64("42")
let text: str = bldc.string.from_u64(42)
```

## `bldc.convert`

Safe conversions return `Option<T>` instead of trapping or silently saturating.

| Function | Result |
|---|---|
| `to_u64(s)` / `to_i64(s)` / `to_u32(s)` / `to_i32(s)` | `Option<T>` from trimmed decimal text; `.None` on invalid text or overflow. |
| `to_f64(s)` / `to_f32(s)` | `Option<T>` from trimmed text; `.None` on invalid text. |
| `to_bool(s)` | `true/yes/y/1` or `false/no/n/0` (case-insensitive), else `.None`. |
| `to_string(value)` | Text of any `Show` value (numbers, booleans, etc.). |
| `from_bool(value)` | `"true"` or `"false"`. |
| `u64_to_i64(n)` / `i64_to_u64(n)` / `u64_to_u32(n)` / `i64_to_i32(n)` | Checked integer conversions; `.None` when out of range. |
| `u64_to_f64(n)` / `i64_to_f64(n)` | Number as `f64` (may round above 2^53). |
| `f64_to_u64(x)` / `f64_to_i64(x)` | Truncated toward zero; `.None` for NaN, negative (for `u64`) or out of range. |
| `bool_to_u64(b)` / `u64_to_bool(n)` | `0`/`1` and `n != 0`. |

```blood
let n = bldc.convert.to_u64("42")            // .Some(42)
let flag = bldc.convert.to_bool(" YES ")     // .Some(true)
let text = bldc.convert.to_string(3.5f64)    // "3.5"
let safe = bldc.convert.f64_to_u64(-1.0)     // .None
```

## `bldc.math`

Floating-point functions take `f64`; integer helpers use `u64` (or `i64` for signed parity). Failing integer functions raise `std.Overflow` instead of trapping or wrapping.

| Function | Result |
|---|---|
| `abs(x)` / `abs_i64(x)` | Absolute value; `abs_i64` fails with `std.Overflow` for `std.i64.MIN`. |
| `min(a, b)` / `max(a, b)` / `clamp(x, lo, hi)` | Ordering and clamping; `clamp` swaps reversed bounds and never traps on NaN bounds. |
| `square(x)` / `cube(x)` / `pow(base, exp)` / `pow_u64(base, exp)` | Powers; `pow_u64` is exact and fails on overflow. |
| `sqrt(x)` / `cbrt(x)` | Square root (NaN for negative input) and cube root. |
| `factorial(n)` / `gcd(a, b)` / `lcm(a, b)` | `n!`, greatest common divisor and least common multiple; overflow-checked. |
| `is_even(n)` / `is_odd(n)` / `is_prime(n)` | Parity (including negatives) and primality via 6k±1 trial division. |
| `round(x)` / `floor(x)` / `ceil(x)` | Rounding helpers. |
| `percentage(part, total)` | `Option<f64>`; `.None` when `total` is zero or NaN. |
| `lerp(a, b, t)` / `lerp_clamped(a, b, t)` | Interpolation; `lerp_clamped` keeps `t` in `[0, 1]`. |
| `average(xs)` / `sum(xs)` / `abs_diff(a, b)` | Mean of `[f64]` (`.None` when empty), checked sum of `[u64]`, and `|a - b|`. |

```blood
let score = bldc.math.clamp(12.0, 0.0, 10.0)     // 10.0
let divisor = bldc.math.gcd(12, 8)              // 4
let prime = bldc.math.is_prime(97)              // true
let half = bldc.math.lerp_clamped(0.0, 10.0, 2.0) // 10.0
let pct = bldc.math.percentage(25.0, 200.0)     // .Some(12.5)
```

## `bldc.io`

**Output:** `print`, `println`, `print_error` (`Error: ...` on stderr), `print_success` (`Success: ...`), `print_warning` (`Warning: ...`).

**Input:** `input`, `inputln`, `input_u64`, `input_i64`, `input_f64`, `input_bool`, `input_char`, `confirm`, `input_with_default`, `input_required`, `password`.

All input helpers strip trailing `\n` / `\r\n`. Typed helpers reprompt on invalid input and fail with `bldc.io.Eof` when stdin closes. `input_with_default` returns the default on blank input or EOF; `confirm` treats blank input as `false` (`[y/N]`); `password` reads without echo through `std.sys.Tty` and needs a terminal.

```blood
pub fn main() -> u8
needs { std.sys.Stdio }
fails { std.sys.IoError, std.Malformed, bldc.io.Eof } {
    let name = bldc.io.input_required("Name: ")?
    let age = bldc.io.input_u64("Age: ")?
    let city = bldc.io.input_with_default("City", "Unknown")?
    let ok = bldc.io.confirm("Save? ")?

    bldc.io.println("Hello $name ($age) from $city")?
    if ok {
        bldc.io.print_success("Saved")?
    } else {
        bldc.io.print_warning("Cancelled")?
    }
    0
}
```

## Testing

```bash
blood check
blood test
blood lint
```

## Requirements

- [BLOOD](https://blood.tools/) v0.0.23 or compatible.
- BLOOD package manager.


## Repository

[GitHub – rachedi-v3x/bloodcore](https://github.com/rachedi-v3x/bloodcore)

## License

See the repository for licensing information.
