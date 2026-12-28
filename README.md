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

## Repository

[GitHub – rachedi-v3x/bloodcore](https://github.com/rachedi-v3x/bloodcore)

## License

See the repository for licensing information.
