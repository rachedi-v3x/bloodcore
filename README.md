BloodCore

BloodCore is a general-purpose utility library for the Blood programming language.

It aims to provide a collection of reusable modules and utilities to simplify development, reduce repetitive code, and extend the everyday capabilities of Blood.

Installation

blood pkg add https://github.com/rachedi-v3x/bloodcore.git --tag v0.1.1 --name bldc
blood pkg lock

Usage

BloodCore uses the "bldc" root namespace.

Its modules can be accessed through their respective namespaces:

bldc.io.some_function()
bldc.strings.some_function()
bldc.math.some_function()
bldc.convert.some_function()

Capabilities

Some modules require specific capabilities.

For example, I/O functions require "Stdio". Grant the required capability to the dependency in your project's "package.blood":

caps: [.Stdio]

Only grant the capabilities required by the modules you use.

Development

BloodCore is designed to be extensible. New modules and utilities will be added over time.

Requirements

- Blood v0.0.23 or compatible.

Repository

https://github.com/rachedi-v3x/bloodcore