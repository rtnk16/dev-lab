# Device tree and overlays

[日本語](device_tree_jp.md) · [Repository](../../README.md) · [Jetson AGX Orin peripherals](jetson_agx_orin_peripherals.md)

What a device tree is, how its source and binary forms relate, how an overlay changes it without rebuilding the whole tree, and how Jetson AGX Orin loads both at boot. The last sections connect this to the 40-pin header pin settings (for example PWM) and to camera (MIPI CSI-2) configuration.

In short:

- A device tree is a parts list and wiring table for the board. The kernel reads it at boot to know which hardware exists.
- An overlay is a small patch to that table, for example "turn on this PWM controller".
- On Jetson, `jetson-io` can create overlays for common 40-pin header functions. Changes take effect after a reboot.

Terms used below:

- **Device tree:** a tree of named nodes with named properties that describes hardware the kernel cannot discover on its own: which controllers exist, their register addresses, interrupts, clocks, and how pins are used.
- **DTS / DTSI:** the human-readable source. `.dts` is a complete board description; `.dtsi` is an include file, usually for an SoC or a module, that several boards share.
- **DTB:** the compiled binary (Flattened Device Tree, FDT) that the bootloader passes to the kernel.
- **Overlay (DTBO):** a small compiled fragment that adds or changes nodes and properties in a base DTB. Its source usually ends in `.dtso` or `.dts`, and the binary ends in `.dtbo`.
- **dtc:** the Device Tree Compiler. It converts DTS to DTB and back.
- **`compatible`:** the property a driver matches on, such as `"vendor,example-pwm"`. Values go from most specific to least specific.
- **`status`:** `"okay"` enables a node and `"disabled"` turns it off. A disabled node gets no device and no driver.
- **Label and phandle:** a label (`pwm1:`) names a node in the source; a phandle is the number the binary uses when one node refers to another (`pwms = <&pwm1 0 20000000>`).
- **Pinmux:** the setting that decides which function (GPIO, PWM, SPI, and so on) a multi-function pin uses. On Jetson it is also described in the device tree.

## Overall structure

```mermaid
flowchart LR
    subgraph HOST["Build or edit (host PC or the Jetson itself)"]
        DTS["Base source<br/>SoC .dtsi + board .dts"]
        DTSO["Overlay source<br/>.dts with /plugin/"]
        DTC1["dtc"]
        DTC2["dtc -@"]
        DTS --> DTC1
        DTSO --> DTC2
    end
    subgraph STORE["Stored on the Jetson"]
        DTB["Base DTB<br/>kernel-dtb partition<br/>or /boot/dtb/"]
        DTBO["Overlay DTBO<br/>/boot/*.dtbo"]
    end
    subgraph BOOT["Boot"]
        UEFI["UEFI / L4TLauncher<br/>reads extlinux.conf"]
        LIVE["Merged tree<br/>passed to the kernel"]
    end
    subgraph LINUX["Linux"]
        CORE["Kernel OF core<br/>creates devices"]
        DRV["Drivers bind by compatible<br/>pwm, spi, camera sensor"]
        NODES["Device nodes<br/>/sys/class/pwm, /dev/spidev*, /dev/video*"]
        FS["/sys/firmware/devicetree/base<br/>read-only view"]
    end
    DTC1 --> DTB
    DTC2 --> DTBO
    DTB --> UEFI
    DTBO -->|"applied at boot"| UEFI
    UEFI --> LIVE --> CORE --> DRV --> NODES
    CORE -.-> FS
```

Read the diagram from left to right. Source files are compiled by `dtc` into binaries, the binaries are stored on the Jetson, the boot firmware picks a base DTB and applies any overlays, and the kernel receives one merged tree. The kernel creates a device for every enabled node, and a driver whose `compatible` list matches binds to it and exposes device nodes. The dotted arrow is a view: you can read the tree the kernel actually got, but you cannot change hardware by writing there.

The smallest useful overlay changes one property:

| Stage | Contents of the `pwm1` node |
|---|---|
| Base DTB | `status = "disabled"` (other properties omitted) |
| Overlay | `&pwm1 { status = "okay"; };` |
| Merged tree | `status = "okay"`; every other property stays as in the base |

The kernel sees only the merged tree, so it creates the PWM device. [The offline example](#example-merging-an-overlay-offline) runs the same change with real commands.

Main points:

- **The device tree is data, not code.** It tells existing drivers what hardware is present and how it is wired. A missing driver cannot be fixed by the device tree alone.
- **Changes apply at the next boot.** On Jetson, the firmware merges overlays before Linux starts. The kernel has an in-kernel overlay API, but it is used by drivers, not by an end-user tool.
- **An overlay changes the base tree; it does not replace it.** It can add nodes, add or change properties, and set `status`. One base DTB with several small overlays is easier to maintain than several full copies of the DTB.

## Components

### Source: DTS and DTSI

- **Responsibility:** describe the hardware in a readable form.
- **Implementation form:** text files. NVIDIA's sources for Jetson ship with the Jetson Linux kernel sources (the files for AGX Orin start with `tegra234-`).
- **Execution environment:** compiled on a host PC (or on the Jetson); never run.
- **Input / output:** input is the hardware design; output is a DTB after compilation.
- **Loading / invocation:** a board `.dts` includes the SoC and module `.dtsi` files with `#include`, then refers to their nodes by label to fill in board details.

A small example in the style the kernel's coding style document recommends (`compatible` first, `status` last):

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

The node name `pwm@3280000` is a generic name plus the unit address (the first `reg` address). The values here are illustrative; take real addresses and `compatible` strings from NVIDIA's sources.

### Compiler: dtc

- **Responsibility:** convert between source and binary, and check syntax.
- **Implementation form:** the `dtc` command (package `device-tree-compiler` on Debian and Ubuntu). The same package has `fdtdump`, `fdtget`, and `fdtoverlay`.
- **Execution environment:** host PC or the Jetson.
- **Input / output:** DTS → DTB or DTBO, and also DTB → DTS for reading.
- **Loading / invocation:** run by hand or by the kernel build.

```bash
dtc -I dts -O dtb -o board.dtb board.dts
```

```bash
dtc -I dtb -O dts -o readable.dts board.dtb
```

Expected result: the first command writes `board.dtb`; the second writes a readable `readable.dts`. Labels are gone in the decompiled file and references appear as phandle numbers. `dtc` prints warnings for questionable but valid structure; read them, but they do not stop the output.

`-@` matters for overlays: it adds a `__symbols__` node that records labels, so an overlay can refer to `&pwm1` by name. The kernel's overlay notes say that if the base tree was not compiled with `-@`, an overlay must use the full path instead of the label.

### Overlay: DTBO

- **Responsibility:** add or change parts of a base tree without rebuilding it.
- **Implementation form:** a source file that starts with `/dts-v1/;` and `/plugin/;`, compiled with `dtc -@` to `.dtbo`.
- **Execution environment:** stored in `/boot/` on Jetson and applied by the boot firmware.
- **Input / output:** input is the base DTB and the overlay; output is a merged tree.
- **Loading / invocation:** on Jetson, listed for the boot firmware by `jetson-io` or by the flash configuration (both described below).

There are two equivalent ways to write the target. The label form, which the kernel documentation prefers because it works wherever that label is in the base tree:

```dts
/dts-v1/;
/plugin/;

&pwm1 {
        status = "okay";
};
```

And the explicit fragment form, which NVIDIA's `jetson-io` examples use:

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

`target-path` (or `target = <&label>`) says where to apply the change; everything inside `__overlay__` is merged into that node. The `&label { };` form is shorthand that `dtc` turns into a fragment.

### Boot-time application on Jetson

- **Responsibility:** choose the base DTB and apply overlays before Linux starts.
- **Implementation form:** NVIDIA's UEFI firmware and its L4TLauncher boot application, which read `/boot/extlinux/extlinux.conf`.
- **Execution environment:** boot firmware, before the kernel.
- **Input / output:** input is a DTB and a list of DTBOs; output is the tree passed to the kernel.
- **Loading / invocation:** runs on every boot.

The *UEFI Adaptation* chapter of the Jetson Linux Developer Guide gives the order for the kernel DTB:

1. The `FDT` line in `/boot/extlinux/extlinux.conf` on the root file system, if it names a usable file.
2. Otherwise, the DTB in the A/B `kernel-dtb` partition on the boot device.
3. Otherwise, the DTB that UEFI itself uses.

Overlays reach the tree in two ways:

- **At flash time:** the board configuration file used by `flash.sh` lists overlays in `OVERLAY_DTB_FILE`. NVIDIA's camera example adds `tegra234-p3737-camera-dual-imx274-overlay.dtbo` this way. An overlay can contain a `board_config` node (board IDs, ODM data, fuse information) so that it applies only to matching hardware.
- **From the root file system:** `jetson-io` writes a `.dtbo` to `/boot/` and adds a new boot entry to `extlinux.conf`. The previous entries stay, so the boot menu can still start the old configuration. In JetPack 6, a boot entry lists overlays with an `OVERLAYS` line, and L4TLauncher applies them only when that entry also loads a DTB with `FDT`. This last detail comes from NVIDIA forum threads and the OE4T (OpenEmbedded for Tegra) documentation rather than from the Developer Guide; check your own `extlinux.conf` after running `jetson-io`.

A typical entry looks like this (paths and file names differ by release; this is an illustration, not a copy of a real file):

```text
LABEL JetsonIO
    MENU LABEL Custom Header Config
    LINUX /boot/Image
    FDT /boot/dtb/kernel_tegra234-p3737-0000+p3701-0005-nv.dtb
    INITRD /boot/initrd
    APPEND ${cbootargs} root=/dev/mmcblk0p1 rw rootwait
    OVERLAYS /boot/jetson-io-hdr40-user-custom.dtbo
```

### Kernel: devices and drivers

- **Responsibility:** turn enabled nodes into devices and bind drivers.
- **Implementation form:** the kernel's Open Firmware (OF) core and each subsystem (PWM, SPI, I2C, V4L2).
- **Execution environment:** Linux kernel.
- **Input / output:** input is the merged tree; output is bound drivers and device nodes for user space.
- **Loading / invocation:** at boot, the kernel walks the tree. For each node with `status = "okay"` (or no `status`), it creates a device; a driver whose match table lists one of the node's `compatible` strings probes it.

For example, enabling the PWM controller node makes the PWM driver probe it, and `/sys/class/pwm/pwmchipN` appears. If the driver is missing or the probe fails, the node is still in the tree but no device node appears; `dmesg` shows the reason.

### Live view: /sys/firmware/devicetree/base

- **Responsibility:** show the tree the kernel actually received, after overlays.
- **Implementation form:** a read-only directory tree: one directory per node and one file per property. `/proc/device-tree` points to the same place.
- **Execution environment:** Linux (sysfs).
- **Loading / invocation:** read with ordinary tools or convert back to DTS.

```bash
cat /sys/firmware/devicetree/base/compatible
```

```bash
dtc -I fs -O dts -o running.dts /sys/firmware/devicetree/base
```

Expected result: the first command prints the board's `compatible` strings separated by NUL characters (they may run together on the screen). The Developer Guide uses it to find the value a custom overlay needs. The second command writes the whole running tree as `running.dts`, which is the most reliable way to check that an overlay was applied.

## Configuring the 40-pin header with jetson-io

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

Expected result: the first `fdtget` prints `disabled` and the second prints `okay`. Compiling `base.dts` without `-@` makes `fdtoverlay` fail, because the overlay cannot find the `pwm1` label; this is the label problem described in the dtc section.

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
