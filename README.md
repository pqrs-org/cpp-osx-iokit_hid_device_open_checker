[![Build Status](https://github.com/pqrs-org/cpp-osx-iokit_hid_device_open_checker/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-iokit_hid_device_open_checker/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-iokit_hid_device_open_checker/blob/main/LICENSE.md)

# cpp-osx-iokit_hid_device_open_checker

A checker whether the current process is granted to open IOHIDDevice.

## Requirements

cpp-osx-iokit_hid_device_open_checker depends the following classes.

- [pqrs::gsl](https://github.com/pqrs-org/cpp-gsl)
- [pqrs::osx::iokit_hid_manager](https://github.com/pqrs-org/cpp-osx-iokit_hid_manager)
- [pqrs::osx::iokit_return](https://github.com/pqrs-org/cpp-osx-iokit_return)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
