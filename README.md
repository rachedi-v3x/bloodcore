# 🩸 BloodCore

**A general-purpose utility library for the [BLOOD](https://blood.tools/) programming language.**

BloodCore is an open-source utility library designed to make everyday development in BLOOD simpler, cleaner, and more convenient.

It provides reusable functions and helper utilities that reduce repetitive code, simplify common programming operations, and extend the standard library with practical functionality.

The goal is to build a lightweight, reliable, and beginner-friendly collection of utilities that developers can easily integrate into their BLOOD projects.

---

## ✨ Features

BloodCore currently provides four utility modules:

| Module | Description |
|:---|:---|
| `bldc.string` | String manipulation, Unicode handling, validation, and conversions. |
| `bldc.convert` | Safe type conversions between strings, numbers, and booleans. |
| `bldc.math` | Mathematical operations, number theory, arithmetic, and interpolation. |
| `bldc.io` | Simplified terminal input, output, and interactive utilities. |

### Design Principles

- **Simplicity:** Easy-to-understand functions with straightforward syntax.
- **Safety:** Checked conversions and overflow-aware operations.
- **Convenience:** Simplify common operations that otherwise require repetitive code.
- **Lightweight:** Built on top of the BLOOD standard library.
- **Modular:** Use only the modules and capabilities your project needs.

---

## 📦 Installation

Add BloodCore to your BLOOD project using the package manager:

```bash
blood pkg add https://github.com/rachedi-v3x/bloodcore.git --tag v0.1.2 --name bldc
blood pkg lock
```

This installs BloodCore under the dependency namespace `bldc`.

### Capabilities

Some BloodCore functions require capabilities provided by BLOOD.

Configure the required capabilities in your project's `package.blood`:

```blood
deps: [
    Dep {
        name: "bldc",
        source: .Git {
            url: "https://github.com/rachedi-v3x/bloodcore.git",
            tag: "v0.1.2"
        },
        caps: [.Stdio, .Tty]
    }
]
```

| Capability | Required For |
|:---|:---|
| `.Stdio` | All `bldc.io` functions. |
| `.Tty` | `bldc.io.password`. |

Only grant the capabilities required by the functionality you use.

---

## 🚀 Usage

BloodCore uses `bldc` as its root namespace.

Import and access its functionality through the corresponding module namespaces.

```blood
bldc.string.some_function()
bldc.convert.some_function()
bldc.math.some_function()
bldc.io.some_function()
```

Each module provides its own collection of reusable utilities.

---

## 📚 Modules

### 1. `bldc.string`

Utilities for manipulating, validating, and converting strings.

| Function | Description |
|:---|:---|
| `to_uppercase(s)` | Converts text to uppercase. |
| `to_lowercase(s)` | Converts text to lowercase. |
| `reverse(s)` | Reverses text (Unicode scalar-safe). |
| `is_numeric(s)` | Checks whether text contains only ASCII digits. |
| `is_alphabetic(s)` | Checks whether all characters are Unicode letters. |
| `is_alphanumeric(s)` | Checks whether all characters are Unicode letters or numbers. |
| `to_u64(s)` | Converts text to `u64`, returning `Option<u64>`. |
| `to_i64(s)` | Converts text to `i64`, returning `Option<i64>`. |
| `to_f64(s)` | Converts text to `f64`, returning `Option<f64>`. |
| `from_u64(n)` | Converts a `u64` into text. |
| `from_i64(n)` | Converts an `i64` into text. |
| `from_f64(n)` | Converts an `f64` into text. |

**Notes:**
- Validation functions return `false` for empty strings.
- `is_numeric()` accepts ASCII digits only. For example, `"42"` is valid, but `"-42"` is not.
- Numeric conversion functions return `.None` when the input is invalid.

**Example:**

```blood
let name: str = bldc.string.to_uppercase("hello")
let reversed: str = bldc.string.reverse(name)

let number: Option<u64> = bldc.string.to_u64("42")
let text: str = bldc.string.from_u64(42)
```

BLOOD's `std.text` already provides convenient methods for common operations such as:

```blood
s.len()
s.is_empty()
s.trim()
s.trim_start()
s.trim_end()
s.contains(x)
s.starts_with(x)
s.ends_with(x)
s.replace(a, b)
s.split(sep)

std.text.join(parts, sep)
std.text.repeat(s, n)
```

---

### 2. `bldc.convert`

A collection of safe and convenient type-conversion utilities.

Conversion functions return `Option<T>` whenever an operation might fail, avoiding unnecessary traps and unsafe conversions.

| Function | Description |
|:---|:---|
| `to_u64(s)` | Converts text into `u64`. |
| `to_i64(s)` | Converts text into `i64`. |
| `to_u32(s)` | Converts text into `u32`. |
| `to_i32(s)` | Converts text into `i32`. |
| `to_f64(s)` | Converts text into `f64`. |
| `to_f32(s)` | Converts text into `f32`. |
| `to_bool(s)` | Converts text into a boolean. |
| `to_string(value)` | Converts any `Show` value into text. |
| `from_bool(value)` | Converts a boolean into `"true"` or `"false"`. |
| `u64_to_i64(n)` | Checked conversion from `u64` to `i64`. |
| `i64_to_u64(n)` | Checked conversion from `i64` to `u64`. |
| `u64_to_u32(n)` | Checked conversion from `u64` to `u32`. |
| `i64_to_i32(n)` | Checked conversion from `i64` to `i32`. |
| `u64_to_f64(n)` | Converts `u64` into `f64`. |
| `i64_to_f64(n)` | Converts `i64` into `f64`. |
| `f64_to_u64(x)` | Converts `f64` into `u64`. |
| `f64_to_i64(x)` | Converts `f64` into `i64`. |
| `bool_to_u64(b)` | Converts `true`/`false` into `1`/`0`. |
| `u64_to_bool(n)` | Converts zero into `false` and nonzero into `true`. |

**Conversion behavior:**

- Text conversions trim surrounding whitespace.
- Invalid input returns `.None`.
- Integer conversions check for overflow and out-of-range values.
- Floating-point to integer conversions truncate toward zero.
- `f64` to integer conversions return `.None` for NaN and out-of-range values.
- Boolean conversion accepts `true`, `yes`, `y`, `1`, `false`, `no`, `n`, and `0` (case-insensitive).

**Example:**

```blood
let number = bldc.convert.to_u64("42")            // .Some(42)
let flag = bldc.convert.to_bool(" YES ")          // .Some(true)
let text = bldc.convert.to_string(3.5f64)         // "3.5"
let safe = bldc.convert.f64_to_u64(-1.0)          // .None
```

---

### 3. `bldc.math`

A collection of mathematical utilities designed to simplify arithmetic, number manipulation, and common mathematical operations.

Floating-point functions use `f64`. Integer helpers use `u64`, or `i64` where signed values are required.

| Function | Description |
|:---|:---|
| `abs(x)` | Returns the absolute value of a number. |
| `abs_i64(x)` | Returns the absolute value of a signed integer. |
| `min(a, b)` | Returns the smaller value. |
| `max(a, b)` | Returns the larger value. |
| `clamp(x, lo, hi)` | Restricts a value to a specified range. |
| `square(x)` | Calculates the square of a number. |
| `cube(x)` | Calculates the cube of a number. |
| `pow(base, exp)` | Calculates a floating-point power. |
| `pow_u64(base, exp)` | Calculates an integer power with overflow checking. |
| `sqrt(x)` | Calculates the square root. |
| `cbrt(x)` | Calculates the cube root. |
| `factorial(n)` | Calculates the factorial of an integer. |
| `gcd(a, b)` | Calculates the greatest common divisor. |
| `lcm(a, b)` | Calculates the least common multiple. |
| `is_even(n)` | Checks whether an integer is even. |
| `is_odd(n)` | Checks whether an integer is odd. |
| `is_prime(n)` | Checks whether a number is prime. |
| `round(x)` | Rounds a floating-point number. |
| `floor(x)` | Rounds down to the nearest integer value. |
| `ceil(x)` | Rounds up to the nearest integer value. |
| `percentage(part, total)` | Calculates a percentage. |
| `lerp(a, b, t)` | Performs linear interpolation. |
| `lerp_clamped(a, b, t)` | Performs interpolation with `t` restricted to `[0, 1]`. |
| `average(xs)` | Calculates the average of an array of `f64`. |
| `sum(xs)` | Calculates the sum of an array of `u64`. |
| `abs_diff(a, b)` | Calculates the absolute difference between two integers. |

**Notes:**

- `average()` returns `Option<f64>` and `.None` for an empty array.
- `percentage()` returns `Option<f64>` and `.None` when the total is zero or NaN.
- `factorial()`, `lcm()`, and integer power operations check for overflow.
- `abs_i64()` fails with `std.Overflow` for `std.i64.MIN`.
- `is_prime()` uses 6k ± 1 trial division.
- `clamp()` handles reversed bounds.

**Example:**

```blood
let score = bldc.math.clamp(12.0, 0.0, 10.0)          // 10.0
let divisor = bldc.math.gcd(12, 8)                   // 4
let prime = bldc.math.is_prime(97)                   // true
let half = bldc.math.lerp_clamped(0.0, 10.0, 2.0)   // 10.0
let pct = bldc.math.percentage(25.0, 200.0)          // .Some(12.5)
```

---

### 4. `bldc.io`

Simplified terminal input and output utilities.

The module provides convenient functions for displaying information, collecting user input, and building interactive command-line applications.

#### Output Functions

| Function | Description |
|:---|:---|
| `print(s)` | Prints text without a newline. |
| `println(s)` | Prints text followed by a newline. |
| `print_error(s)` | Displays an error message on stderr. |
| `print_success(s)` | Displays a success message. |
| `print_warning(s)` | Displays a warning message. |

#### Input Functions

| Function | Description |
|:---|:---|
| `input(prompt)` | Reads user input. |
| `inputln(prompt)` | Reads a line of user input. |
| `input_u64(prompt)` | Reads an unsigned integer. |
| `input_i64(prompt)` | Reads a signed integer. |
| `input_f64(prompt)` | Reads a floating-point number. |
| `input_bool(prompt)` | Reads a boolean value. |
| `input_char(prompt)` | Reads a character. |
| `confirm(prompt)` | Requests a yes/no confirmation. |
| `input_with_default(prompt, default)` | Reads input with a default value. |
| `input_required(prompt)` | Requests non-empty input. |
| `password(prompt)` | Reads a password without displaying it. |

**Input behavior:**

- Input functions remove trailing `\n` and `\r\n`.
- Typed input functions reprompt when the entered value is invalid.
- Input operations fail with `bldc.io.Eof` when standard input closes.
- `input_with_default()` returns the default value when the input is empty or EOF occurs.
- `confirm()` treats empty input as `false` (`[y/N]`).
- `password()` uses `std.sys.Tty` to read input without echo and requires a terminal.

**Example:**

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

---

## 🧪 Testing

BloodCore includes tests for its utility modules.

Run the following commands from the project directory:

```bash
blood check
blood test
blood lint
```

These commands help verify the code, run tests, and check code quality.

---

## ⚙️ Requirements

- [BLOOD](https://blood.tools/) v0.0.23 or compatible.
- BLOOD package manager.

---

## 🤝 Contributing

BloodCore is an evolving open-source project, and contributions are welcome.

You can contribute by:

- Reporting bugs and unexpected behavior.
- Suggesting useful functions and new modules.
- Improving existing implementations.
- Submitting pull requests.
- Helping improve documentation and examples.

The goal is to make BloodCore a useful resource for the growing BLOOD developer community.

---

## 🗺️ Roadmap

BloodCore will continue evolving with additional modules, utilities, and improvements.

Future development aims to expand its functionality while maintaining its core principles:

- Simple and readable APIs.
- Safe and predictable behavior.
- Minimal unnecessary complexity.
- Consistent naming and documentation.

---

## 📂 Repository

**GitHub:** [rachedi-v3x/BloodCore](https://github.com/rachedi-v3x/bloodcore)

---

## 📄 License

See the repository for licensing information.

---

<p align="center">
  🩸 <b>BloodCore</b><br>
  <i>Making BLOOD development simpler, one utility at a time.</i>
</p>
