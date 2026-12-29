# Device tree and overlays

[日本語](device_tree_jp.md) · [Repository](../../README.md) · [Jetson AGX Orin peripherals](jetson_agx_orin_peripherals.md)

This note explains what a device tree is, how an overlay changes it, and how Jetson AGX Orin applies both at boot. It is for engineers who know embedded hardware but are new to device trees. The later sections cover the 40-pin header (for example PWM) and camera (MIPI CSI-2) settings.

In short:

- **A device tree is a parts list and wiring table for the board.** It tells the kernel about hardware that the kernel cannot discover on its own.
- **An overlay is a small patch to that table,** for example "turn on this PWM controller".
- **On Jetson, the boot firmware applies the overlay before Linux starts,** so changes take effect after a reboot. `jetson-io` can create overlays for common 40-pin header functions.

## Overall structure

This is what happens when you enable a PWM controller with an overlay:

```mermaid
flowchart TB
    DTB["<b>Base DTB</b><br/>PWM controller: disabled"]
    DTBO["<b>Overlay (DTBO)</b><br/>change it to okay"]
    MERGE["<b>1. Boot firmware</b><br/>merges the two"]
    KERNEL["<b>2. Linux kernel</b><br/>creates a PWM device"]
    DRIVER["<b>3. PWM driver</b><br/>starts controlling the device"]
    APP["<b>4. Application</b><br/>uses PWM through /sys/class/pwm"]
    DTB --> MERGE
    DTBO --> MERGE
    MERGE -->|"one merged tree"| KERNEL --> DRIVER --> APP
```

The arrows show the order of events at boot. The two boxes at the top are files stored on the Jetson. The firmware merges them, and the kernel sees only the result:

| Stage | Contents of the PWM controller entry |
|---|---|
| Base DTB | `status = "disabled"` (other properties omitted) |
| Overlay | `&pwm1 { status = "okay"; };` |
| Merged tree | `status = "okay"`; every other property stays as in the base |

Two points follow from this:

- **A device tree is data, not code.** It tells existing drivers what hardware is present and how it is wired. If the driver itself is missing, the device tree cannot fix that.
- **An overlay changes the base tree; it does not replace it.** One base DTB with several small overlays is easier to maintain than several full copies of the DTB.

The rest of this note follows the same order: write the files, let the firmware merge them, and check the result in Linux.

## Writing a device tree: DTS

A device tree is written as text called **DTS** (Device Tree Source). It is a tree of **nodes**, usually one per piece of hardware, and each node has **properties**:

```dts
/* soc.dtsi: the SoC defines the controller but leaves it off */
pwm1: pwm@3280000 {
        compatible = "vendor,example-pwm";
        reg = <0x3280000 0x10000>;
        #pwm-cells = <2>;
        status = "disabled";
};

/* board.dts: the board turns it on because the pin is wired */
&pwm1 {
        status = "okay";
};
```

| Part | Meaning |
|---|---|
| `pwm1:` | A **label**: a name for referring to this node from elsewhere in the source, as `&pwm1` |
| `pwm@3280000` | The node name: a generic name plus the first address in `reg` |
| `compatible` | The name a driver looks for. When there are several, they go from most specific to least specific |
| `reg` | The register address and size |
| `#pwm-cells` | How many values another node must give when it refers to this PWM controller |
| `status` | `"okay"` enables the node; `"disabled"` means no device is created and no driver is used |

The example has two parts because the source is split between files. A `.dtsi` file holds what several boards share, usually an SoC or a module. A `.dts` file describes one complete board: it takes in the `.dtsi` with `#include` and fills in the board's own details. Nodes can also describe interrupts, clocks, and how pins are used.

The values here are illustrative; take real addresses and `compatible` strings from NVIDIA's sources. They ship with the Jetson Linux kernel sources, and the files for AGX Orin start with `tegra234-`. The property order (`compatible` first, `status` last) follows the kernel's coding style document.

## Compiling it: dtc

The boot firmware and the kernel read a binary, not the text. The `dtc` command (Device Tree Compiler) converts between them:

```mermaid
flowchart LR
    DTS["Base source<br/>.dts + .dtsi"] -->|"dtc -@"| DTB["Base DTB<br/>.dtb"]
    DTSO["Overlay source<br/>.dts or .dtso"] -->|"dtc -@"| DTBO["Overlay<br/>.dtbo"]
```

You can run it on a host PC or on the Jetson. On Debian and Ubuntu it is in the `device-tree-compiler` package, together with `fdtdump`, `fdtget`, and `fdtoverlay`. The kernel build also runs it for you. The binary format is called Flattened Device Tree (FDT), which is where the `fdt` in these names comes from.

To compile, and to turn a binary back into text for reading:

```bash
dtc -I dts -O dtb -o board.dtb board.dts
```

```bash
dtc -I dtb -O dts -o readable.dts board.dtb
```

Expected result: the first command writes `board.dtb`; the second writes a readable `readable.dts`. `dtc` prints warnings for questionable but valid structure; read them, but they do not stop the output.

**Labels normally disappear in the binary.** References such as `pwms = <&pwm1 0 20000000>` become numbers called **phandles**, so the decompiled file shows numbers instead of `&pwm1`. This matters for overlays, which look up nodes by label. The `-@` option keeps the labels by recording them in a `__symbols__` node. The kernel's overlay notes say that if the base tree was not compiled with `-@`, an overlay must use the full path instead of the label. That is why the diagram uses `-@` for both files.

## Changing it: overlays

An overlay is a source file that starts with `/dts-v1/;` and `/plugin/;`, compiled with `dtc -@` to a `.dtbo` file. It can add nodes, add or change properties, and set `status`. There are two ways to say which node to change.

**With a label.** The kernel documentation prefers this form because it works wherever that label is in the base tree:

```dts
/dts-v1/;
/plugin/;

&pwm1 {
        status = "okay";
};
```

**With an explicit fragment.** NVIDIA's `jetson-io` examples use this form:

```dts
/dts-v1/;
/plugin/;

/ {
        fragment@0 {
                target-path = "/";
                __overlay__ {
                        my-custom-property = "This Is My Overlay";
                };
        };
};
```

`target-path` (or `target = <&label>`) says where to apply the change, and everything inside `__overlay__` is merged into that node. The label form is shorthand: `dtc` turns it into a fragment like this one.

## Applying it at boot on Jetson

On every boot, NVIDIA's UEFI firmware and its boot application, L4TLauncher, run before the kernel. They read `/boot/extlinux/extlinux.conf`, choose a base DTB, apply the overlays, and pass the merged tree to the kernel.

**Which base DTB is used.** The *UEFI Adaptation* chapter of the Jetson Linux Developer Guide gives this order:

1. The `FDT` line in `/boot/extlinux/extlinux.conf` on the root file system, if it names a usable file.
2. Otherwise, the DTB in the A/B `kernel-dtb` partition on the boot device.
3. Otherwise, the DTB that UEFI itself uses.

**How to register an overlay.** There are two ways:

| | From the running system | At flash time |
|---|---|---|
| Suited to | Trying settings on a Developer Kit | Building a custom board or a fixed product configuration |
| How | `jetson-io` writes a `.dtbo` to `/boot/` and adds a boot entry to `extlinux.conf` | List it in `OVERLAY_DTB_FILE` in the board configuration file used by `flash.sh` |
| Good to know | The previous entries stay, so the boot menu can still start the old configuration | A `board_config` node (board IDs, ODM data, fuse information) can limit the overlay to matching hardware |

NVIDIA's camera example uses the flash-time way to add `tegra234-p3737-camera-dual-imx274-overlay.dtbo`.

A boot entry that uses an overlay looks like this (paths and file names differ by release; this is an illustration, not a copy of a real file):

```text
LABEL JetsonIO
    MENU LABEL Custom Header Config
    LINUX /boot/Image
    FDT /boot/dtb/kernel_tegra234-p3737-0000+p3701-0005-nv.dtb
    INITRD /boot/initrd
    APPEND ${cbootargs} root=/dev/mmcblk0p1 rw rootwait
    OVERLAYS /boot/jetson-io-hdr40-user-custom.dtbo
```

The two lines to look at are `FDT` (the base) and `OVERLAYS` (the changes). In JetPack 6, L4TLauncher applies `OVERLAYS` only when the same entry also has `FDT`. This detail comes from NVIDIA forum threads and the OE4T (OpenEmbedded for Tegra) documentation rather than from the Developer Guide; check your own `extlinux.conf` after running `jetson-io`.

The kernel also has an API for applying overlays, but it is used by drivers and is not a tool for end users.

## Using it in Linux

At boot, the kernel walks the merged tree and creates a device for each node with `status = "okay"` (or with no `status`). A driver that lists one of the node's `compatible` strings is then matched to the device and initializes it. This step is called **probe**.

For example, enabling the PWM controller node makes the PWM driver probe it, and `/sys/class/pwm/pwmchipN` appears. SPI, I2C, and cameras work the same way. If the driver is missing or the probe fails, the node is still in the tree but no device node appears; `dmesg` shows the reason.

### Checking the tree the kernel received

`/sys/firmware/devicetree/base` shows the tree after overlays, with one directory per node and one file per property. `/proc/device-tree` points to the same place. It is read-only: you cannot change hardware by writing there.

```bash
cat /sys/firmware/devicetree/base/compatible
```

```bash
dtc -I fs -O dts -o running.dts /sys/firmware/devicetree/base
```

Expected result: the first command prints the board's `compatible` strings separated by NUL characters (they may run together on the screen). The Developer Guide uses it to find the value a custom overlay needs. The second command writes the whole running tree as `running.dts`, which is the most reliable way to check that an overlay was applied.

## Configuring the 40-pin header with jetson-io

Many header pins can serve several functions. The setting that chooses one of them (GPIO, PWM, SPI, and so on) is called **pinmux**, and on Jetson it is also described in the device tree.

`jetson-io` (in `/opt/nvidia/jetson-io/`) changes header pin functions by generating a DTB or DTBO and a boot entry; the change applies after a reboot. Without it, pin settings are fixed at flash time and changing them means editing NVIDIA's Pinmux spreadsheet and reflashing.

| Command | Use |
|---|---|
| `sudo /opt/nvidia/jetson-io/jetson-io.py` | Text menu: configure pins by hand or for a known add-on, then save and reboot |
| `config-by-pin.py -p <pin>` | Show the current function of one pin (`-l` lists headers, `-n` selects a header) |
| `config-by-function.py -l all` | List the functions that can be enabled (`-l enabled` shows active ones) |
| `config-by-function.py -o dtbo <functions>` | Write one overlay per changed header to `/boot/` (`-o dt` writes a full DTB and a boot entry instead) |
| `config-by-hardware.py -l` / `-n "<name>"` | List or apply overlays for add-on hardware, including your own |

`config-by-function.py` and `config-by-hardware.py` cannot be combined in one run; use the `jetson-io.py` menu to do both.

### Writing your own overlay for jetson-io

`jetson-io` lists a custom overlay only if the overlay defines three root properties:

- **`overlay-name`:** a unique name shown in the menu.
- **`jetson-header-name`:** which connector it is for. For AGX Orin, use `"Jetson 40pin Header"`, `"Jetson M.2 Key E Slot"`, or `"Jetson AGX CSI Connector"`.
- **`compatible`:** the board strings it supports. For the AGX Orin Developer Kit these are `nvidia,p3737-0000+p3701-0000`, `nvidia,p3737-0000+p3701-0004`, and `nvidia,p3737-0000+p3701-0005`. Use the value from `/sys/firmware/devicetree/base/compatible` on your board.

```dts
/dts-v1/;
/plugin/;

/ {
        overlay-name = "My Jetson Overlay";
        jetson-header-name = "Jetson 40pin Header";
        compatible = "nvidia,p3737-0000+p3701-0005";

        fragment@0 {
                target-path = "/";
                __overlay__ {
                        my-custom-property = "This Is My Overlay";
                };
        };
};
```

```bash
dtc -O dtb -o my-overlay.dtbo -@ my-overlay.dts
sudo cp my-overlay.dtbo /boot
sudo /opt/nvidia/jetson-io/config-by-hardware.py -l
sudo /opt/nvidia/jetson-io/config-by-hardware.py -n "My Jetson Overlay"
```

Expected result: the list shows "My Jetson Overlay", and the last command creates a boot entry that uses it. After a reboot, `/sys/firmware/devicetree/base/my-custom-property` exists and contains the string. This example only adds a harmless property, so it is a safe first test of the whole flow.

A practical way to write a real overlay is to let `jetson-io` generate one, then read and modify it:

```bash
sudo /opt/nvidia/jetson-io/config-by-function.py -o dtbo <function>
dtc -I dtb -O dts -o my-overlay.dts /boot/jetson-io-hdr40-user-custom.dtbo
```

`<function>` is a name from `config-by-function.py -l all`. The decompiled file shows which pinmux nodes and properties `jetson-io` changed.

## Connection to PWM and MIPI CSI-2

- **PWM on the header:** two things must be true for a PWM output: the pin's pinmux selects the PWM function, and the PWM controller node is enabled. `jetson-io` handles both for the header pins it supports. As the [peripherals note](jetson_agx_orin_peripherals.md#pwm) says, some header functions need board changes on the Developer Kit, so first check which pin can carry PWM. After a reboot, `/sys/class/pwm/` should list the controller.
- **Camera sensors:** a CSI-2 sensor is described by a device tree node under its I2C bus, with its power, clock, and reset GPIOs, the link to NVCSI and VI, and one subnode per sensor mode. The mode properties (`num_lanes`, `pix_clk_hz`, `line_length`, and others) are explained in the [MIPI CSI-2 note](mipi_csi.md#device-tree-properties-to-match). NVIDIA ships camera module overlays (file names start with `tegra234-p3737-camera-`), and the `"Jetson AGX CSI Connector"` header name lets `jetson-io` offer them.
- **Other buses:** the same pattern applies to I2C clock rates (`clock-frequency`, see the [I2C note](i2c.md)) and to SPI peripherals that need a kernel driver (a child node of the SPI controller, see the [SPI note](spi.md)).

## Example: merging an overlay offline

This example shows the overlay mechanism on any Linux PC with the `device-tree-compiler` package, without a Jetson. It uses an illustrative base tree, not NVIDIA's.

`base.dts`:

```dts
/dts-v1/;

/ {
        compatible = "example,board";

        pwm1: pwm@3280000 {
                compatible = "vendor,example-pwm";
                reg = <0x3280000 0x10000>;
                status = "disabled";
        };
};
```

`enable-pwm.dts`:

```dts
/dts-v1/;
/plugin/;

&pwm1 {
        status = "okay";
};
```

```bash
dtc -@ -I dts -O dtb -o base.dtb base.dts
dtc -@ -I dts -O dtb -o enable-pwm.dtbo enable-pwm.dts
fdtoverlay -i base.dtb -o merged.dtb enable-pwm.dtbo
fdtget base.dtb /pwm@3280000 status
fdtget merged.dtb /pwm@3280000 status
```

Expected result: the first `fdtget` prints `disabled` and the second prints `okay`. Compiling `base.dts` without `-@` makes `fdtoverlay` fail, because the overlay cannot find the `pwm1` label; this is the label problem described in [Compiling it: dtc](#compiling-it-dtc).

These commands were not run while writing this note: `device-tree-compiler` could not be installed in the authoring environment.

## Common problems

| Symptom | Likely cause |
|---|---|
| The overlay seems ignored after reboot | The wrong boot entry started (check the default `LABEL` in `extlinux.conf`), the entry has no `FDT` line, or the overlay's `compatible` does not match the board |
| `jetson-io` does not list a custom overlay | `overlay-name`, `jetson-header-name`, or `compatible` is missing or wrong, or the file is not in `/boot/` |
| Applying fails with a missing label | The base DTB was compiled without `-@`; use `target-path` or the full path form |
| The node is in the tree but no device appears | `status` is still `"disabled"`, the driver is not built or loaded, or the probe failed (check `dmesg`) |
| A pin still behaves as GPIO | The pinmux was not changed, or another node also claims the pin |
| The board does not boot after a change | Select an older entry in the boot menu; `jetson-io` keeps previous configurations |

## References

The NVIDIA and kernel pages below were read on 2026-12-12. The `OVERLAYS` line behavior is from community sources and NVIDIA forum threads, as noted in the text. The facts about `status` defaults, `/proc/device-tree`, and `fdtoverlay` come from general knowledge of Linux and dtc, not from these pages.

- NVIDIA, *Jetson Linux Developer Guide* r36.5.2, Configuring the Jetson Expansion Headers: https://docs.nvidia.com/jetson/archives/r36.5.2/DeveloperGuide/HR/ConfiguringTheJetsonExpansionHeaders.html
- NVIDIA, *Jetson Linux Developer Guide* r36.2, UEFI Adaptation: https://docs.nvidia.com/jetson/archives/r36.2/DeveloperGuide/SD/Bootloader/UEFI.html
- Linux kernel documentation, *Devicetree Overlay Notes*: https://docs.kernel.org/devicetree/overlay-notes.html
- Linux kernel documentation, *Linux and the Devicetree* (usage model): https://docs.kernel.org/devicetree/usage-model.html
- Linux kernel documentation, *Devicetree Sources (DTS) Coding Style*: https://docs.kernel.org/next/devicetree/bindings/dts-coding-style.html
- OE4T, *extlinux.conf support* (community, OpenEmbedded for Tegra): https://oe4t.github.io/master/extlinux.conf-support.html
