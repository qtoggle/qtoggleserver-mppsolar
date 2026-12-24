## About

This is an addon for [qToggleServer](https://github.com/qtoggle/qtoggleserver).

It provides MPP Solar inverters (and similar) support for qToggleServer.

Currently, only status reading is supported. No changes to the inverter configuration can be done via this add-on.


## Install

Install the `qtoggleserver-mppsolar` package as shown in
[Add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons#installation), then restart qToggleServer.


## Supported Models

Currently supported models include:

 * GK
 * MK
 * LV
 * MAX


## Usage

In qToggleServer, open _Peripherals_, choose _Add Peripheral_ and pick _MPP Solar Inverter (Serial)_ or _MPP Solar
Inverter (Bluetooth)_ as the driver. The form describes each field. See [Peripheral
Drivers](https://github.com/qtoggle/qtoggleserver/wiki/Peripheral-Drivers) for more.

The Bluetooth connection is limited to just a few read-only inverter properties.
