# 🩸 BloodCore

**A general-purpose utility library for the [BLOOD](https://blood.tools/) programming language.**

BloodCore is an open-source utility library designed to make everyday development in BLOOD simpler, cleaner, and more convenient.

It provides reusable functions and helper utilities that reduce repetitive code, simplify common programming operations, and extend the standard development experience with practical functionality.

The goal is to build a lightweight, reliable, and beginner-friendly collection of utilities that developers can easily integrate into their BLOOD projects.

---
## 🖥️ Showcase

### One Stockroom App, Written Twice

The same interactive inventory management application, implemented in two ways:

- **Native BLOOD** — Using the standard language features.
- **BloodCore** — Using reusable utilities from the BloodCore library.

Both implementations provide the same functionality:

- Add and remove products.
- Sell and restock inventory.
- Search for products.
- Generate inventory reports.
- Validate user input.

\<p align="center">
&#x20; \<img src="showcase/assets/showcase-preview\.png"
&#x20;      alt="BloodCore Showcase Preview"
&#x20;      width="100%">
\</p>

### 📊 The Difference

| Implementation | Lines of Code |
| :------------- | ------------: |
| Native BLOOD   |           215 |
| With BloodCore |           140 |

**BloodCore achieves 34.9% fewer lines of code**, saving 75 lines while maintaining the same application functionality.

\<p align="center">   \<img src="showcase/assets/native-blood.png"        width="49%"        alt="Native BLOOD implementation">   \<img src="showcase/assets/bloodcore-version.png"        width="49%"        alt="BloodCore implementation"> \</p>

\<p align="center">   \<strong>Native BLOOD vs. BloodCore\</strong>\<br>   Less boilerplate. More reusable utilities. Cleaner code. \</p>

### 🔍 Explore the Comparison

\<p align="center">   \<a href="showcase/bloodcore-comparison.html">     \<strong>Explore the Interactive Comparison →\</strong>   \</a> \</p>

This example demonstrates how BloodCore reduces repetitive code and simplifies everyday development while keeping application logic readable, organized, and focused.

---
## ✨ Features

BloodCore currently provides six utility modules:

| Module | Description |
|:---|:---|
| `bldc.string` | String manipulation, Unicode handling, validation, and number conversions. |
| `bldc.convert` | Safe conversions between strings, integers, floats, and booleans. |
| `bldc.math` | Arithmetic, number theory, integer helpers, and interpolation. |
| `bldc.file` | File and directory operations, path helpers, hashing, JSON, and temporary files. |
| `bldc.time` | Timestamps, calendar dates, durations, formatting, and stopwatches. |
| `bldc.io` | Simplified terminal input, output, and interactive utilities. |

### Design Principles

- **Simplicity:** Easy-to-understand functions with straightforward syntax.
- **Safety:** Checked conversions and overflow-aware operations.
- **Convenience:** Reduce repetitive code for common programming tasks.
- **Lightweight:** Built on top of the BLOOD standard library.
- **Modular:** Use only the modules and capabilities your project needs.

---

## 📦 Installation

Add BloodCore **v0.1.5** to your BLOOD project using the package manager:

```bash
blood pkg add https://github.com/rachedi-v3x/bloodcore.git --tag v0.1.5 --name bldc
blood pkg lock
```

This installs BloodCore under the dependency namespace `bldc`.

### Capabilities

Some BloodCore functions require capabilities provided by BLOOD.

Configure the dependency and the capabilities required by the functions you use in your project's `package.blood`:

```blood
deps: [
    Dep {
        name: "bldc",
        source: .Git {
            url: "https://github.com/rachedi-v3x/bloodcore.git",
            tag: "v0.1.5"
        },
        caps: [.Stdio, .Tty, .Fs, .Env, .Clock]
    }
]
```

| Capability | Required For |
|:---|:---|
| `.Stdio` | All `bldc.io` functions. |
| `.Tty` | `bldc.io.password`. |
| `.Fs` | Most `bldc.file` filesystem operations. |
| `.Env` | `bldc.file.temp_file()` and `bldc.file.temp_dir()`. |
| `.Clock` | Clock-dependent `bldc.time` functions, including current-time and sleep operations. |

`bldc.file` path-only helpers do not require filesystem capabilities. `.Fs` covers the filesystem operations except temporary file/directory creation, which needs `.Env`.
Grant only the capabilities required by the functionality you use.

---

## 🚀 Usage

BloodCore uses `bldc` as its root namespace. Access each module through its corresponding namespace:

```blood
bldc.string.some_function()
bldc.convert.some_function()
bldc.math.some_function()
bldc.file.some_function()
bldc.time.some_function()
bldc.io.some_function()
```

Replace `some_function()` with a function available in the selected module.

---

## 📚 Modules

### 1. `bldc.string`

Utilities for manipulating, validating, and converting strings.

| Function | Description |
|:---|:---|
| `to_uppercase(s)` | Converts text to Unicode uppercase. |
| `to_lowercase(s)` | Converts text to Unicode lowercase. |
| `reverse(s)` | Reverses text (Unicode scalar-safe). |
| `is_numeric(s)` | Checks whether non-empty text contains only ASCII digits. |
| `is_alphabetic(s)` | Checks whether all characters are Unicode letters. |
| `is_alphanumeric(s)` | Checks whether all characters are Unicode letters or numbers. |
| `to_u64(s)` / `to_i64(s)` / `to_f64(s)` | Converts decimal text into a number, returning `Option<T>`. |
| `from_u64(n)` / `from_i64(n)` / `from_f64(n)` | Converts a number into decimal text. |

**Notes:**

- Validation functions return `false` for empty strings.
- `is_numeric()` accepts ASCII digits only. For example, `"42"` is valid, but `"-1"` is not.
- Numeric conversion functions return `.None` when the input is invalid.

**Example:**

```blood
let name: str = bldc.string.to_uppercase("  café  ".trim())
let back: str = bldc.string.reverse(name)
let count: Option<u64> = bldc.string.to_u64("42")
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

Conversions that might fail return `Option<T>` instead of trapping or silently saturating.

| Function | Description |
|:---|:---|
| `to_u64(s)` / `to_i64(s)` | Converts trimmed decimal text into 64-bit integers. |
| `to_u32(s)` / `to_i32(s)` | Converts trimmed decimal text into 32-bit integers. |
| `to_f64(s)` / `to_f32(s)` | Converts trimmed text into floating-point numbers. |
| `to_bool(s)` | Converts supported text values into a boolean. |
| `to_string(value)` | Converts any `Show` value into text. |
| `from_bool(value)` | Converts a boolean into `"true"` or `"false"`. |
| `u64_to_i64(n)` / `i64_to_u64(n)` | Checked conversion between signed and unsigned 64-bit integers. |
| `u64_to_u32(n)` / `i64_to_i32(n)` | Checked conversion to 32-bit integers. |
| `u64_to_f64(n)` / `i64_to_f64(n)` | Converts an integer into `f64`. |
| `f64_to_u64(x)` / `f64_to_i64(x)` | Converts `f64` into an integer, truncating toward zero. |
| `bool_to_u64(b)` / `u64_to_bool(n)` | Converts between booleans and `0`/`1` or zero/nonzero values. |

**Conversion behavior:**

- Text conversions trim surrounding whitespace.
- Invalid input returns `.None`.
- Integer conversions check for overflow and out-of-range values.
- Floating-point to integer conversions truncate toward zero.
- `f64` to integer conversions return `.None` for NaN and out-of-range values; negative values also return `.None` when converting to `u64`.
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

Mathematical utilities for arithmetic, number manipulation, and common mathematical operations.

Floating-point functions take `f64`. Integer helpers use `u64`, or `i64` where signed values are required. Failing integer operations raise `std.Overflow` instead of trapping or wrapping.

| Function | Description |
|:---|:---|
| `abs(x)` / `abs_i64(x)` | Absolute value; `abs_i64` fails with `std.Overflow` for `std.i64.MIN`. |
| `min(a, b)` / `max(a, b)` | Returns the smaller or larger value. |
| `clamp(x, lo, hi)` | Restricts a value to a range; reversed bounds are swapped. |
| `square(x)` / `cube(x)` | Calculates the square or cube of a number. |
| `pow(base, exp)` | Calculates a floating-point power. |
| `pow_u64(base, exp)` | Calculates an exact integer power and fails on overflow. |
| `sqrt(x)` / `cbrt(x)` | Calculates the square root or cube root. `sqrt` returns NaN for negative input. |
| `factorial(n)` | Calculates the factorial of an integer. |
| `gcd(a, b)` / `lcm(a, b)` | Calculates the greatest common divisor or least common multiple. |
| `is_even(n)` / `is_odd(n)` | Checks integer parity, including negative values. |
| `is_prime(n)` | Checks primality using 6k ± 1 trial division. |
| `round(x)` / `floor(x)` / `ceil(x)` | Provides common rounding operations. |
| `percentage(part, total)` | Calculates a percentage and returns `Option<f64>`. |
| `lerp(a, b, t)` | Performs linear interpolation. |
| `lerp_clamped(a, b, t)` | Performs interpolation with `t` restricted to `[0, 1]`. |
| `average(xs)` | Calculates the average of `[f64]`; `.None` when empty. |
| `sum(xs)` | Calculates the checked sum of `[u64]`. |
| `abs_diff(a, b)` | Calculates the absolute difference between two integers. |

**Notes:**

- `percentage()` returns `.None` when `total` is zero or NaN.
- `factorial()`, `lcm()`, and integer power operations check for overflow.
- `clamp()` swaps reversed bounds and does not trap on NaN bounds.

**Example:**

```blood
let score = bldc.math.clamp(12.0, 0.0, 10.0)       // 10.0
let divisor = bldc.math.gcd(12, 8)                // 4
let prime = bldc.math.is_prime(97)                // true
let half = bldc.math.lerp_clamped(0.0, 10.0, 2.0) // 10.0
let pct = bldc.math.percentage(25.0, 200.0)       // .Some(12.5)
```

---

### 4. `bldc.file`

Filesystem utilities for working with files, directories, paths, JSON data, and temporary files.

Filesystem helpers use the capability-based `std.sys.Fs` service. Temporary files and directories also require `std.sys.Env`. Path-only helpers do not require filesystem capabilities.

All filesystem functions raise `std.sys.IoError`. Text-reading functions also raise `std.Malformed` when the file contains invalid UTF-8. `read_json()` raises `std.json.Bad` when JSON decoding fails.

`r#move` uses a raw identifier because `move` is a keyword in BLOOD.

| Function | Description |
|:---|:---|
| `filename(path)` / `extension(path)` / `stem(path)` / `parent(path)` | Returns path components as `Option<str>`; dotfiles have no extension. |
| `join_path(base, child)` | Joins path components using the host path separator. |
| `normalize_path(path)` | Performs lexical `.` and `..` path cleanup. |
| `absolute_path(path)` / `canonicalize(path)` | Resolves a path against the working directory and follows symlinks. |
| `read(path)` / `read_text(path)` | Reads a complete UTF-8 text file. |
| `read_bytes(path)` | Reads a file as raw `Vec<u8>` bytes. |
| `read_lines(path)` | Reads text lines without their line endings. |
| `write(path, text)` / `write_text(path, text)` | Creates or atomically replaces a text file. |
| `write_bytes(path, bytes)` | Creates or atomically replaces a file with bytes. |
| `write_lines(path, lines)` | Writes lines with newline endings. |
| `append(path, text)` / `append_text(path, text)` | Appends text, creating the file if it does not exist. |
| `append_bytes(path, bytes)` | Appends bytes, creating the file if it does not exist. |
| `create(path)` | Creates an empty file. |
| `delete(path)` | Removes a file. |
| `clear(path)` | Empties a file. |
| `truncate(path, len)` | Resizes a file to an exact length. |
| `copy(from, to)` | Copies a file and returns the copied byte length. |
| `r#move(from, to)` / `rename(from, to)` | Renames a file, atomically replacing the target. |
| `exists(path)` / `is_file(path)` / `is_dir(path)` / `is_empty(path)` | Checks file or directory properties. |
| `size(path)` | Returns the file size in bytes. |
| `permissions(path)` | Returns permission bits (`mode & 0o777`). |
| `modified_time(path)` | Returns the modification time as `std.time.Timestamp`. |
| `create_dir(path)` | Creates a directory. |
| `create_dirs(path)` / `ensure_dir(path)` | Creates missing parent directories (`mkdir -p` behavior). |
| `remove_dir(path)` | Removes a directory. |
| `remove_dir_all(path)` | Removes a directory tree recursively. |
| `list_dir(dir)` | Returns child names in a directory. |
| `walk_dir(root)` | Returns full paths of recursive entries. |
| `find_files(root)` / `find_dirs(root)` | Finds files or directories recursively. |
| `count_files(root)` / `count_dirs(root)` | Counts entries below the root, excluding the root itself. |
| `recursive_size(path)` | Calculates the checked total byte size of a directory tree. |
| `current_dir()` | Returns the process working directory as a resolved path; requires `.Fs`. |
| `temp_file(prefix)` / `temp_dir(prefix)` | Creates an exclusive scratch file or directory under the host temporary directory; requires `.Env`. |
| `file_hash(path)` | Returns a lowercase hexadecimal BLAKE3 digest. |
| `compare_files(a, b)` | Checks whether two files contain identical bytes. |
| `ensure_file(path)` | Creates missing parent directories and an empty file if absent. |
| `read_json<T>(path)` / `write_json<T>(path, value)` | Reads or writes values implementing `std.Json`; writes use atomic text replacement. |

**Filesystem behavior:**

- `exists()` counts dangling symlinks.
- `is_file()` and `is_dir()` do not follow a trailing symlink.
- Recursive directory listing includes symlinks but never follows them.
- `write()` and related write helpers use atomic replacement.
- `recursive_size()` checks for integer overflow.

**Scope notes:**

- `bldc.file` does not provide `change_dir()` because BLOOD has no corresponding API.
- `available_space()` is not provided because BLOOD has no `statvfs` API.

**Example:**

```blood
pub fn main() -> u8
needs { std.sys.Fs, std.sys.Stdio }
fails { std.sys.IoError, std.Malformed, std.json.Bad } {
    bldc.file.create_dirs("/tmp/bldc-app/data")?

    let path = bldc.file.join_path("/tmp/bldc-app/data", "notes.txt")
    bldc.file.write_text(path, "hello\n")?
    bldc.file.append_text(path, "world\n")?

    bldc.file.write_json("/tmp/bldc-app/data/state.json", 42u64)?
    let n: u64 = bldc.file.read_json("/tmp/bldc-app/data/state.json")?

    bldc.io.println("Read $n")?
    0
}
```

---

### 5. `bldc.time`

Date, time, timestamp, duration, and stopwatch utilities built on `std.time` and `std.sys.Clock`.

Functions that read the clock, local time zone, or perform sleeps require `std.sys.Clock`. Date parsing and constructors return `Option<T>` instead of trapping. Checked arithmetic raises `std.Overflow` when numeric ranges are exceeded.

| Function | Description |
|:---|:---|
| `now()` / `today()` | Returns the current UTC timestamp or local date. |
| `timestamp(seconds)` / `timestamp_ms(ms)` | Builds an `Option<std.time.Timestamp>` from Unix time; `.None` on overflow. |
| `unix_seconds(t)` / `unix_milliseconds(t)` | Returns whole Unix seconds or milliseconds, floored toward negative infinity. |
| `timezone_offset(t)` | Returns the local time-zone offset in seconds. |
| `date_of(t)` / `time_of(t)` | Extracts the local date or `std.time.TimeOfDay` from a timestamp. |
| `date(year, month, day)` | Builds a checked `std.time.Date`. |
| `is_valid_date(...)` | Checks whether a date is valid. |
| `time(hour, minute, second)` | Builds a checked `std.time.TimeOfDay`. |
| `weekday(d)` | Returns the `std.time.Weekday` for a date. |
| `day_of_year(d)` | Returns the 1-based day number within the year. |
| `week_of_year(d)` | Returns the ISO 8601 week number. |
| `is_leap(year)` | Checks whether a year is a leap year. |
| `days_in_month(year, month)` | Returns the number of days in a month, or `0` for an invalid month. |
| `add_days()` / `sub_days()` | Adds or subtracts days, returning `Option<std.time.Date>`. |
| `add_months()` / `sub_months()` | Adds or subtracts months, clamping the day to the destination month's length. |
| `add_years()` / `sub_years()` | Adds or subtracts years, clamping the day when necessary. |
| `days_between(a, b)` | Returns the signed number of days between two dates. |
| `days_until(target)` / `days_since(past)` | Returns day counts relative to the local current date. |
| `age(birth)` | Calculates whole years elapsed since a birth date. |
| `is_same_day` / `is_same_month` / `is_same_year` | Compares dates by day, month, or year. |
| `is_weekend(d)` / `is_weekday(d)` | Checks whether a date falls on a weekend or weekday. |
| `next_weekday(d, w)` / `previous_weekday(d, w)` | Finds the nearest matching weekday, including the current day (`0..=6` days away). |
| `format(t)` | Formats local time as `YYYY-MM-DD HH:MM:SS`. |
| `format_iso8601(t)` | Formats a timestamp as UTC RFC 3339 text (`Z`). |
| `format_date(d)` / `format_time(t)` | Formats a date or 24-hour time. |
| `to_12_hour(t)` | Formats a time using a 12-hour clock. |
| `parse(text)` | Parses RFC 3339 / ISO 8601 text into `Option<std.time.Timestamp>`. |
| `start_of_day(t)` / `end_of_day(t)` | Returns local day boundaries as timestamps. |
| `duration_since` / `duration_until` | Calculates duration spans between timestamps. |
| `elapsed_since` | Calculates elapsed time since a timestamp. |
| `stopwatch()` | Creates a monotonic `std.time.Timer`. |
| `elapsed_ms(timer)` | Returns elapsed stopwatch time in milliseconds. |
| `sleep(d)` / `sleep_ms(ms)` | Performs a blocking sleep. |
| `countdown(seconds)` | Performs a countdown. |
| `milliseconds(n)` / `seconds(n)` / `minutes(n)` / `hours(n)` / `days(n)` | Creates checked `std.time.Duration` values. |
| `duration_format(d)` | Formats a duration compactly, for example `1h 2m 3s`. |

**Example:**

```blood
pub fn main() -> u8
needs { std.sys.Clock, std.sys.Stdio }
fails { std.sys.IoError, std.Overflow, std.NotFound, std.Malformed } {
    let start = bldc.time.stopwatch()
    let label = bldc.time.format(bldc.time.now())?

    bldc.time.sleep_ms(10u64)

    let birthday = bldc.time.date(2000u32.to_i32(), 6u8, 15u8).get()?

    bldc.io.println(
        "$label (${bldc.time.elapsed_ms(start)} ms, age ${bldc.time.age(birthday)?})"
    )?

    0
}
```

---

### 6. `bldc.io`

Simplified terminal input and output utilities for interactive command-line applications.

#### Output Functions

| Function | Description |
|:---|:---|
| `print(s)` | Prints text without a newline. |
| `println(s)` | Prints text followed by a newline. |
| `print_error(s)` | Displays an error message on stderr (`Error: ...`). |
| `print_success(s)` | Displays a success message (`Success: ...`). |
| `print_warning(s)` | Displays a warning message (`Warning: ...`). |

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

- Input helpers remove trailing `\n` and `\r\n`.
- Typed input helpers reprompt when the entered value is invalid.
- Input operations fail with `bldc.io.Eof` when standard input closes.
- `input_with_default()` returns the default value on blank input or EOF.
- `confirm()` treats blank input as `false` (`[y/N]`).
- `password()` reads without echo through `std.sys.Tty` and requires a terminal.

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

Run the following commands from the BloodCore project directory:

```bash
blood check
blood test
blood lint
```

These commands check the project, run its tests, and perform linting.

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
- Improving documentation and examples.

The goal is to make BloodCore a useful resource for the growing BLOOD developer community.

---

## 🗺️ Roadmap

BloodCore will continue to evolve with additional modules, utilities, and improvements.

Future development aims to expand its functionality while maintaining the project's core principles:

- Simple and readable APIs.
- Safe and predictable behavior.
- Minimal unnecessary complexity.
- Consistent naming and documentation.

---

## 📂 Repository

**GitHub:** [rachedi-v3x/BloodCore](https://github.com/rachedi-v3x/bloodcore)

**Version documented:** `v0.1.5`

---

## 📄 License

See the repository for licensing information.

---

<p align="center">
  🩸 <b>BloodCore</b><br>
  <i>Making BLOOD development simpler, one utility at a time.</i>
</p>
