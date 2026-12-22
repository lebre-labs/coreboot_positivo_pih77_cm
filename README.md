# coreboot_positivo_pih77_cm
Coreboot support for Positivo PIH77-CM motherboard

## Overview

The Positivo PIH77CM is an Intel H77-based motherboard designed for Intel's Sandy Bridge and Ivy Bridge desktop processors.

![mainboard](images/mainboard.jpeg)

## Original Firmware

The motherboard originally shipped with proprietary, AMI-based UEFI firmware. As of this writing, we have been unable to find an official firmware download provided by Positivo.

Most firmware files available for this (and similar) motherboards appear to be dumps obtained from physical hardware.

## Flashing

The board can be flashed internally, without the need for an external programmer.

According to the current flash layout, the BIOS and GbE regions are writable by default, while the Intel ME and Flash Descriptor regions are read-only.

The motherboard also features a Flash Override jumper. Shorting pins 1–2 overrides the default flash access restrictions, allowing the entire image to be written.

The jumper's behavior and exact pin configuration should be verified before attempting to flash the full image.

![flash_override](images/flash_override.jpeg)

The Flash Override jumper is labeled `E50` on the motherboard.

## Current coreboot Status

The port is currently undergoing testing and validation before being submitted for upstream review.

### Confirmed Working

- libgfxinit
- All four memory slots (tested with 4 × 4 GB DIMMs)
- Five SATA ports
- Successful boot into SeaBIOS
- Successful boot into Ubuntu 24.04 (kernel 7.0.0-42)
- PCI device enumeration and initialization
- Intel Ethernet controller

### TODO

- [ ] iGPU with VGA Option ROM
- [ ] Intel Graphics Driver on Windows with libgfxinit (currently won't install)
- [ ] Intel Management Engine (ME) interface
- [ ] CMOS configuration and persistence
- [ ] `data.vbt` — required for certain graphics drivers and configurations
- [ ] ACPI implementation and validation
- [ ] Suspend-to-RAM (S3) support

### Untested

The following features have not yet been tested:

- Parallel port (LPT)
- Serial port (COM1)
