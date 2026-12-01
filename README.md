# Mecha Comet Keyboard Extension - ZMK Firmware

Community [ZMK](https://zmk.dev) firmware for the **Mecha Comet Keyboard Extension**, the keyboard
of the Mecha Comet. It attaches to the Comet with magnetic pogo pins and also works on its own over
USB-C. It comes in QWERTY, QWERTZ and AZERTY layouts with ZMK Studio, and has a Mecha Pivot Pip
pointing stick.

> [!IMPORTANT]
> This firmware is not actively maintained: the keyboard's main firmware is QMK with Vial. Pull
> requests are welcome and may be merged. The QWERTZ and AZERTY keymaps are still copies of QWERTY.

## Building

The firmware is built in a [west](https://docs.zephyrproject.org/latest/develop/west/index.html)
workspace. This repository is its manifest: `west update` fetches ZMK, Zephyr and the other modules
next to it, and `west patch apply` applies the patches listed in
[`zephyr/patches.yml`](zephyr/patches.yml).

You need the host tools of the
[Zephyr Getting Started Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).
As in that guide, the Python packages go into a
[virtual environment](https://docs.python.org/3/library/venv.html), so they stay apart from your
system Python. Set up the workspace once:

```sh
mkdir mecha-comet-keyboard-ws
cd mecha-comet-keyboard-ws
python3 -m venv .venv
source .venv/bin/activate
pip install west
west init -m https://github.com/mecha-org/mecha-comet-keyboard-zmk
west update
west packages pip --install
west patch apply
west zephyr-export
west sdk install -t arm-zephyr-eabi
```

`west sdk install` installs the Zephyr SDK version that this Zephyr needs, with only the ARM
toolchain. If you already cloned the repository, run `west init -l mecha-comet-keyboard-zmk` in the
folder that holds the clone instead of `west init -m`.

In every new terminal, activate the environment again with `source .venv/bin/activate` in the
workspace folder. Build from the workspace folder. The result is `build/zephyr/zmk.bin`:

```sh
west build -p -s zmk/app -b mecha_comet_keyboard//zmk -S studio-rpc-usb-uart -- \
  -DZMK_CONFIG="$PWD/mecha-comet-keyboard-zmk/config" -DCONFIG_ZMK_STUDIO=y
```

- Press Fn + Ctrl (`&studio_unlock`) before making changes in ZMK Studio. Without ZMK Studio, leave
  out `-S studio-rpc-usb-uart` and `-DCONFIG_ZMK_STUDIO=y`.
- For a keyboard without the Pivot Pip board, add `-S no-pivot-pip` before the `--`.
- With a 1.65 V divider on ADS1115 AIN3, add `-S pivot-pip-ref` before the `--` for finer Pivot Pip
  steps.
- For another layout, add
  `-DKEYMAP_FILE="$PWD/mecha-comet-keyboard-zmk/config/mecha_comet_keyboard_azerty.keymap"`, or
  `mecha_comet_keyboard_qwertz.keymap`.

[`build.yaml`](build.yaml) lists the images that CI builds: the three that are released, and some
development builds that are only checked. [`config`](config) has the keymaps and the options.
To update the workspace, run `west patch clean`, then `west update`, then `west patch apply`.

## Flashing

The MCXC243 has a USB bootloader in its ROM, so no debug probe is needed. Start it in one of two
ways:

- Press Fn + the Num key at the bottom right (`&bootloader` on the Function layer).
- Hold the BOOT pin (PTA4) low while plugging in the keyboard.

The keyboard then shows up on USB as `15a2:0073`. Flash it with `blhost` from NXP's
[SPSDK](https://pypi.org/project/spsdk) (`pip install spsdk`):

```sh
blhost -u 0x15a2:0x0073 flash-erase-region 0x0 0x1c000
blhost -u 0x15a2:0x0073 write-memory 0x0 build/zephyr/zmk.bin
blhost -u 0x15a2:0x0073 reset
```

This erases only the firmware, the first 112 KB. The last 16 KB keep the ZMK settings, such as
changes made with ZMK Studio; `flash-erase-all` would erase them too. On Linux, `blhost` needs
access to the device: run it with `sudo`, or add a udev rule such as
`SUBSYSTEM=="hidraw", ATTRS{idVendor}=="15a2", ATTRS{idProduct}=="0073", TAG+="uaccess"`.

## Local development

To change Pivot Pip together with the keyboard, work in `modules/lib/mecha-pivot-pip`. It is a
normal git checkout, and a build uses what is in it, committed or not. Use a branch there, and run
`west update -k` so that west keeps it instead of moving back to the revision of `west.yml`. To use
a clone somewhere else, add `-DZMK_EXTRA_MODULES=/path/to/mecha-pivot-pip-zephyr` to the build. It
replaces the copy in the workspace.

## License

Licensed under the [BSD 3-Clause license](LICENSE).
