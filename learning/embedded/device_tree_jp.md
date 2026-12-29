# デバイスツリーとオーバーレイ

[English](device_tree.md) · [リポジトリ](../../README_jp.md) · [Jetson AGX Orinのペリフェラル](jetson_agx_orin_peripherals_jp.md)

デバイスツリーとは何か、オーバーレイでどう変更するか、Jetson AGX Orinが起動時にそれらをどう適用するかを説明します。組み込みハードウェアの経験はあるが、デバイスツリーは初めてというエンジニアを対象にしています。後半では、40ピンヘッダ（PWMなど）とカメラ（MIPI CSI-2）の設定を扱います。

要点：

- **デバイスツリーは、ボードの部品表と配線表のようなものです。** カーネルが自分では見つけられないハードウェアを、カーネルに教えます。
- **オーバーレイは、その表に当てる小さな差分です。** たとえば「このPWMコントローラを有効にする」といった変更を表します。
- **Jetsonでは、Linuxが起動する前に起動ファームウェアがオーバーレイを適用します。** そのため、変更は再起動後に反映されます。40ピンヘッダの一般的な機能のオーバーレイは`jetson-io`で作れます。

## 全体像

オーバーレイでPWMコントローラを有効にすると、次のように進みます。

```mermaid
flowchart TB
    DTB["<b>元のDTB</b><br/>PWMコントローラ：無効"]
    DTBO["<b>オーバーレイ（DTBO）</b><br/>有効に変更する"]
    MERGE["<b>1. 起動ファームウェア</b><br/>2つを統合する"]
    KERNEL["<b>2. Linuxカーネル</b><br/>PWMのデバイスを作る"]
    DRIVER["<b>3. PWMドライバ</b><br/>デバイスの制御を始める"]
    APP["<b>4. アプリケーション</b><br/>/sys/class/pwmからPWMを使う"]
    DTB --> MERGE
    DTBO --> MERGE
    MERGE -->|"統合した1つのツリー"| KERNEL --> DRIVER --> APP
```

矢印は起動時に進む順番です。上の2つはJetsonに保存されたファイルです。ファームウェアがこれらを統合し、カーネルには統合した結果だけが見えます。

| 段階 | PWMコントローラの記述 |
|---|---|
| 元のDTB | `status = "disabled"`（ほかのプロパティは省略） |
| オーバーレイ | `&pwm1 { status = "okay"; };` |
| 統合したツリー | `status = "okay"`。ほかのプロパティは元のまま |

ここから2つのことが言えます。

- **デバイスツリーはコードではなくデータです。** 既にあるドライバに、どんなハードウェアがあり、どう配線されているかを伝えます。ドライバ自体がない場合は、デバイスツリーでは解決できません。
- **オーバーレイは元のツリーを置き換えず、変更します。** 1つの元のDTBといくつかの小さなオーバーレイの組み合わせのほうが、DTBを丸ごと何種類も持つより管理しやすくなります。

以降もこの順番で、ファイルを書き、ファームウェアに統合させ、Linuxで結果を確かめるところまでを説明します。

## デバイスツリーを書く：DTS

デバイスツリーは、**DTS**（Device Tree Source）というテキストで書きます。通常はハードウェア1つにつき1つの**ノード**があり、各ノードが**プロパティ**を持つツリーです。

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

| 部分 | 意味 |
|---|---|
| `pwm1:` | **ラベル**。ソースの別の場所から`&pwm1`としてこのノードを参照するための名前 |
| `pwm@3280000` | ノード名。一般的な名前と、`reg`の最初のアドレスの組み合わせ |
| `compatible` | ドライバが探す名前。複数あるときは、具体的なものから一般的なものの順に並べる |
| `reg` | レジスタのアドレスとサイズ |
| `#pwm-cells` | ほかのノードがこのPWMコントローラを参照するときに渡す値の数 |
| `status` | `"okay"`ならノードを有効にする。`"disabled"`ならデバイスは作られず、ドライバも使われない |

例が2つに分かれているのは、ソースを複数のファイルに分けるからです。`.dtsi`には、SoCやモジュールなど複数のボードで共有する内容を書きます。`.dts`は1つのボード全体の記述で、`#include`で`.dtsi`を取り込み、ボード固有の内容を埋めます。ノードには、割り込み、クロック、ピンの使い方なども書けます。

ここの値は説明用です。実際のアドレスや`compatible`の文字列はNVIDIAのソースから取ってください。Jetson Linuxのカーネルソースに含まれており、AGX Orin用のファイル名は`tegra234-`で始まります。プロパティの順番（`compatible`を最初、`status`を最後）は、カーネルのコーディングスタイル文書に従っています。

## コンパイルする：dtc

起動ファームウェアとカーネルが読むのは、テキストではなくバイナリです。`dtc`コマンド（Device Tree Compiler）で変換します。

```mermaid
flowchart LR
    DTS["元のソース<br/>.dts＋.dtsi"] -->|"dtc -@"| DTB["元のDTB<br/>.dtb"]
    DTSO["オーバーレイのソース<br/>.dtsまたは.dtso"] -->|"dtc -@"| DTBO["オーバーレイ<br/>.dtbo"]
```

ホストPCでもJetson上でも実行できます。DebianやUbuntuでは`device-tree-compiler`パッケージに入っており、`fdtdump`、`fdtget`、`fdtoverlay`も一緒に入ります。カーネルのビルド中にも自動で実行されます。バイナリの形式はFlattened Device Tree（FDT）と呼ばれ、コマンド名の`fdt`はここから来ています。

コンパイルするコマンドと、バイナリを読めるテキストに戻すコマンドは次のとおりです。

```bash
dtc -I dts -O dtb -o board.dtb board.dts
```

```bash
dtc -I dtb -O dts -o readable.dts board.dtb
```

期待する結果：1つ目のコマンドで`board.dtb`ができ、2つ目で読める形の`readable.dts`ができます。`dtc`は、文法上は正しくても怪しい構造に警告を出します。警告は読んでおくべきですが、出力は作られます。

**ラベルは、通常はバイナリに残りません。** `pwms = <&pwm1 0 20000000>`のような参照は**phandle**という番号に変わるため、逆変換したファイルでは`&pwm1`の代わりに番号が表示されます。これは、ラベルでノードを探すオーバーレイで問題になります。`-@`を付けると、ラベルを`__symbols__`ノードに記録して残せます。カーネルのオーバーレイの文書によると、元のツリーを`-@`なしでコンパイルした場合、オーバーレイはラベルの代わりにフルパスを使う必要があります。図でどちらにも`-@`を付けているのはこのためです。

## 変更する：オーバーレイ

オーバーレイは、`/dts-v1/;`と`/plugin/;`で始まるソースファイルを、`dtc -@`で`.dtbo`にコンパイルしたものです。ノードの追加、プロパティの追加・変更、`status`の設定ができます。どのノードを変えるかの書き方は2通りあります。

**ラベルを使う形。** 元のツリーのどこにそのラベルがあっても使えるため、カーネルの文書はこちらをすすめています。

```dts
/dts-v1/;
/plugin/;

&pwm1 {
        status = "okay";
};
```

**フラグメントを明示する形。** NVIDIAの`jetson-io`の例はこちらを使っています。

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

`target-path`（または`target = <&label>`）が変更する場所を示し、`__overlay__`の中身がそのノードに統合されます。ラベルを使う形は省略形で、`dtc`がこのようなフラグメントに変換します。

## Jetsonの起動時に適用する

起動のたびに、カーネルより前にNVIDIAのUEFIファームウェアと、そのブート用アプリケーションL4TLauncherが動きます。これらが`/boot/extlinux/extlinux.conf`を読み、元のDTBを選び、オーバーレイを適用し、統合したツリーをカーネルに渡します。

**どの元のDTBを使うか。** Jetson Linux Developer Guideの*UEFI Adaptation*の章は、次の順で選ぶとしています。

1. ルートファイルシステムの`/boot/extlinux/extlinux.conf`の`FDT`行が、使えるファイルを指していればそれを使う。
2. なければ、起動デバイスのA/Bの`kernel-dtb`パーティションにあるDTBを使う。
3. それもなければ、UEFI自身が使っているDTBを使う。

**オーバーレイの登録方法。** 2通りあります。

| | 起動済みのJetsonから | 書き込み（flash）時 |
|---|---|---|
| 向いている場面 | Developer Kitで設定を試す | 独自のボードや、製品用の固定の構成を作る |
| 方法 | `jetson-io`が`.dtbo`を`/boot/`に書き、`extlinux.conf`に起動エントリを追加する | `flash.sh`が使うボードの設定ファイルの`OVERLAY_DTB_FILE`に並べる |
| 知っておくこと | 以前のエントリは残るので、起動メニューから古い設定でも起動できる | `board_config`ノード（ボードID、ODMデータ、ヒューズ情報）で、条件に合うハードウェアだけに適用できる |

NVIDIAのカメラの例では、書き込み時の方法で`tegra234-p3737-camera-dual-imx274-overlay.dtbo`を追加しています。

オーバーレイを使う起動エントリは次のような形です（パスやファイル名はリリースで違います。実物の写しではなく説明用です）。

```text
LABEL JetsonIO
    MENU LABEL Custom Header Config
    LINUX /boot/Image
    FDT /boot/dtb/kernel_tegra234-p3737-0000+p3701-0005-nv.dtb
    INITRD /boot/initrd
    APPEND ${cbootargs} root=/dev/mmcblk0p1 rw rootwait
    OVERLAYS /boot/jetson-io-hdr40-user-custom.dtbo
```

見るべき行は、`FDT`（元のDTB）と`OVERLAYS`（変更）の2つです。JetPack 6では、L4TLauncherが`OVERLAYS`を適用するのは、同じエントリに`FDT`もあるときだけです。この点はDeveloper Guideではなく、NVIDIAのフォーラムとOE4T（OpenEmbedded for Tegra）の文書によるものです。`jetson-io`を実行したあとで、自分の`extlinux.conf`を確認してください。

カーネルにもオーバーレイを適用するAPIがありますが、これはドライバが使うもので、利用者向けのツールではありません。

## Linuxで使う

カーネルは起動時に統合したツリーをたどり、`status = "okay"`の（または`status`のない）ノードごとにデバイスを作ります。次に、そのノードの`compatible`の文字列のどれかに対応するドライバが選ばれ、デバイスを初期化します。この初期化を**probe**と呼びます。

たとえばPWMコントローラのノードを有効にすると、PWMドライバがprobeし、`/sys/class/pwm/pwmchipN`が現れます。SPI、I2C、カメラも同じ仕組みです。ドライバがない場合やprobeに失敗した場合、ノードはツリーにあってもデバイスノードは現れません。理由は`dmesg`に出ます。

### カーネルが受け取ったツリーを確認する

`/sys/firmware/devicetree/base`で、オーバーレイ適用後のツリーを見られます。ノードごとに1つのディレクトリ、プロパティごとに1つのファイルがあります。`/proc/device-tree`も同じ場所を指しています。読み取り専用なので、書き込んでハードウェアを変えることはできません。

```bash
cat /sys/firmware/devicetree/base/compatible
```

```bash
dtc -I fs -O dts -o running.dts /sys/firmware/devicetree/base
```

期待する結果：1つ目のコマンドは、ボードの`compatible`の文字列をNUL文字で区切って表示します（画面ではつながって見えることがあります）。Developer Guideは、自作オーバーレイに書く値を調べるのにこれを使っています。2つ目のコマンドは、動いているツリー全体を`running.dts`に書き出します。オーバーレイが適用されたかを確かめる最も確実な方法です。

## jetson-ioで40ピンヘッダを設定する

ヘッダのピンの多くは、複数の機能を持っています。どの機能（GPIO、PWM、SPIなど）で使うかを決める設定を**ピンマックス（pinmux）**と呼び、Jetsonではこれもデバイスツリーで記述します。

`jetson-io`（`/opt/nvidia/jetson-io/`）は、DTBかDTBOと起動エントリを作ることでヘッダのピンの機能を変えます。変更は再起動後に反映されます。これを使わない場合、ピンの設定は書き込み時に固定され、変えるにはNVIDIAのPinmuxスプレッドシートを編集して書き込み直す必要があります。

| コマンド | 用途 |
|---|---|
| `sudo /opt/nvidia/jetson-io/jetson-io.py` | テキストメニュー。ピンを手動で、または既知の拡張ボード向けに設定し、保存して再起動します |
| `config-by-pin.py -p <pin>` | 1つのピンの現在の機能を表示します（`-l`でヘッダの一覧、`-n`でヘッダを選択） |
| `config-by-function.py -l all` | 有効にできる機能の一覧を表示します（`-l enabled`で有効なものだけ） |
| `config-by-function.py -o dtbo <functions>` | 変更したヘッダごとにオーバーレイを1つ`/boot/`に書きます（`-o dt`なら代わりにDTB全体と起動エントリを作ります） |
| `config-by-hardware.py -l`／`-n "<name>"` | 拡張ハードウェア用のオーバーレイ（自作も含む）を一覧表示・適用します |

`config-by-function.py`と`config-by-hardware.py`は一度に組み合わせて使えません。両方を設定するには`jetson-io.py`のメニューを使います。

### jetson-io用のオーバーレイを自作する

`jetson-io`が自作オーバーレイを一覧に出すのは、ルートに次の3つのプロパティがあるときだけです：

- **`overlay-name`：** メニューに表示する一意の名前。
- **`jetson-header-name`：** 対象のコネクタ。AGX Orinでは`"Jetson 40pin Header"`、`"Jetson M.2 Key E Slot"`、`"Jetson AGX CSI Connector"`のどれかです。
- **`compatible`：** 対応するボードの文字列。AGX Orin Developer Kitでは`nvidia,p3737-0000+p3701-0000`、`nvidia,p3737-0000+p3701-0004`、`nvidia,p3737-0000+p3701-0005`です。自分のボードの`/sys/firmware/devicetree/base/compatible`の値を使ってください。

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

期待する結果：一覧に「My Jetson Overlay」が表示され、最後のコマンドでそれを使う起動エントリができます。再起動後、`/sys/firmware/devicetree/base/my-custom-property`ができ、中に文字列が入っています。この例は害のないプロパティを追加するだけなので、流れ全体を安全に試す最初のテストに向いています。

実際に使うオーバーレイは、`jetson-io`に作らせてから、読んで書き換えるのが手早い方法です：

```bash
sudo /opt/nvidia/jetson-io/config-by-function.py -o dtbo <function>
dtc -I dtb -O dts -o my-overlay.dts /boot/jetson-io-hdr40-user-custom.dtbo
```

`<function>`には`config-by-function.py -l all`で表示される名前を入れます。逆変換したファイルを見ると、`jetson-io`がどのピンマックスのノードとプロパティを変えたかが分かります。

## PWMとMIPI CSI-2とのつながり

- **ヘッダのPWM：** PWMを出力するには2つの条件があります。ピンのピンマックスがPWMの機能を選んでいることと、PWMコントローラのノードが有効なことです。`jetson-io`は、対応するヘッダのピンについて両方を設定します。[ペリフェラルのノート](jetson_agx_orin_peripherals_jp.md#pwm)にあるとおり、Developer Kitではボードの改造が必要なヘッダ機能もあるので、先にどのピンでPWMを出せるかを確認してください。再起動後、`/sys/class/pwm/`にコントローラが表示されるはずです。
- **カメラセンサー：** CSI-2センサーは、I2Cバスの下のデバイスツリーのノードで記述します。電源、クロック、リセット用GPIO、NVCSIとVIへのつながり、センサーモードごとのサブノードを含みます。モードのプロパティ（`num_lanes`、`pix_clk_hz`、`line_length`など）は[MIPI CSI-2のノート](mipi_csi_jp.md#合わせるべきデバイスツリーのプロパティ)で説明しています。NVIDIAはカメラモジュール用のオーバーレイを提供しており（ファイル名は`tegra234-p3737-camera-`で始まります）、`"Jetson AGX CSI Connector"`というヘッダ名によって`jetson-io`がそれらを選択肢に出します。
- **ほかのバス：** 同じ考え方は、I2Cのクロック周波数（`clock-frequency`、[I2Cのノート](i2c_jp.md)を参照）や、カーネルドライバが必要なSPIの周辺機器（SPIコントローラの子ノード、[SPIのノート](spi_jp.md)を参照）にも当てはまります。

## 例：オーバーレイをオフラインで統合する

この例は、`device-tree-compiler`パッケージのあるLinux PCで、Jetsonなしにオーバーレイの仕組みを確かめるものです。元のツリーは説明用で、NVIDIAのものではありません。

`base.dts`：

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

`enable-pwm.dts`：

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

期待する結果：1つ目の`fdtget`は`disabled`、2つ目は`okay`を表示します。`base.dts`を`-@`なしでコンパイルすると、オーバーレイが`pwm1`のラベルを見つけられず`fdtoverlay`が失敗します。これが[コンパイルする：dtc](#コンパイルするdtc)で説明したラベルの問題です。

このノートの作成時には、作成環境に`device-tree-compiler`をインストールできなかったため、これらのコマンドは実行していません。

## よくある問題

| 症状 | 考えられる原因 |
|---|---|
| 再起動してもオーバーレイが効いていないように見える | 違う起動エントリで起動した（`extlinux.conf`の既定の`LABEL`を確認）、エントリに`FDT`行がない、またはオーバーレイの`compatible`がボードと合っていない |
| `jetson-io`に自作オーバーレイが表示されない | `overlay-name`、`jetson-header-name`、`compatible`がないか間違っている、またはファイルが`/boot/`にない |
| ラベルが見つからず適用に失敗する | 元のDTBが`-@`なしでコンパイルされている。`target-path`かフルパスの形を使う |
| ノードはツリーにあるがデバイスが現れない | `status`が`"disabled"`のまま、ドライバがビルドまたは読み込みされていない、またはprobeに失敗した（`dmesg`を確認） |
| ピンがGPIOのまま動く | ピンマックスが変わっていない、または別のノードも同じピンを使おうとしている |
| 変更後にボードが起動しない | 起動メニューで古いエントリを選ぶ。`jetson-io`は以前の設定を残している |

## 参考資料

以下のNVIDIAとカーネルのページは2026年12月12日に読みました。`OVERLAYS`行の動きは、本文に書いたとおりコミュニティの資料とNVIDIAのフォーラムによるものです。`status`の既定値、`/proc/device-tree`、`fdtoverlay`に関する説明は、これらのページではなく、Linuxとdtcについての一般的な知識に基づいています。

- NVIDIA, *Jetson Linux Developer Guide* r36.5.2, Configuring the Jetson Expansion Headers: https://docs.nvidia.com/jetson/archives/r36.5.2/DeveloperGuide/HR/ConfiguringTheJetsonExpansionHeaders.html
- NVIDIA, *Jetson Linux Developer Guide* r36.2, UEFI Adaptation: https://docs.nvidia.com/jetson/archives/r36.2/DeveloperGuide/SD/Bootloader/UEFI.html
- Linuxカーネルのドキュメント, *Devicetree Overlay Notes*: https://docs.kernel.org/devicetree/overlay-notes.html
- Linuxカーネルのドキュメント, *Linux and the Devicetree*（利用モデル）: https://docs.kernel.org/devicetree/usage-model.html
- Linuxカーネルのドキュメント, *Devicetree Sources (DTS) Coding Style*: https://docs.kernel.org/next/devicetree/bindings/dts-coding-style.html
- OE4T, *extlinux.conf support*（コミュニティ、OpenEmbedded for Tegra）: https://oe4t.github.io/master/extlinux.conf-support.html
