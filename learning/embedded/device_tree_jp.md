# デバイスツリーとオーバーレイ

[English](device_tree.md) · [リポジトリ](../../README_jp.md) · [Jetson AGX Orinのペリフェラル](jetson_agx_orin_peripherals_jp.md)

デバイスツリーとは何か、ソースとバイナリの関係、ツリー全体を作り直さずに変更できるオーバーレイの仕組み、Jetson AGX Orinが起動時にそれらを読み込む方法を説明します。最後の章では、40ピンヘッダのピン設定（PWMなど）やカメラ（MIPI CSI-2）の設定とのつながりを説明します。

要点：

- デバイスツリーは、ボードの部品表と配線表のようなものです。カーネルは起動時にこれを読み、どんなハードウェアがあるかを知ります。
- オーバーレイは、その表に当てる小さな差分です。たとえば「このPWMコントローラを有効にする」といった変更を表します。
- Jetsonでは、40ピンヘッダの一般的な機能のオーバーレイを`jetson-io`で作れます。変更は再起動後に反映されます。

この文書で使う用語：

- **デバイスツリー：** 名前付きのノードとプロパティからなるツリーで、カーネルが自分では見つけられないハードウェアを記述します。どのコントローラがあるか、レジスタのアドレス、割り込み、クロック、ピンの使い方などです。
- **DTS／DTSI：** 人が読めるソースです。`.dts`はボード全体の記述で、`.dtsi`は複数のボードで共有するインクルードファイル（主にSoCやモジュール用）です。
- **DTB：** コンパイルしたバイナリ（Flattened Device Tree、FDT）です。ブートローダがカーネルに渡します。
- **オーバーレイ（DTBO）：** 元のDTBにノードやプロパティを追加・変更する、小さなコンパイル済みの断片です。ソースの拡張子は多くの場合`.dtso`か`.dts`、バイナリは`.dtbo`です。
- **dtc：** Device Tree Compilerです。DTSをDTBに変換し、逆の変換もできます。
- **`compatible`：** ドライバが照合に使うプロパティで、`"vendor,example-pwm"`のような値です。具体的なものから一般的なものの順に並べます。
- **`status`：** `"okay"`でノードを有効にし、`"disabled"`で無効にします。無効なノードにはデバイスもドライバも作られません。
- **ラベルとphandle：** ラベル（`pwm1:`）はソース上でノードに付ける名前です。phandleは、あるノードが別のノードを参照するとき（`pwms = <&pwm1 0 20000000>`）にバイナリで使う番号です。
- **ピンマックス（pinmux）：** 多機能ピンをどの機能（GPIO、PWM、SPIなど）で使うかを決める設定です。Jetsonではこれもデバイスツリーで記述します。

## 全体像

```mermaid
flowchart LR
    subgraph HOST["ビルド・編集（ホストPCまたはJetson上）"]
        DTS["元のソース<br/>SoCの.dtsi＋ボードの.dts"]
        DTSO["オーバーレイのソース<br/>/plugin/付きの.dts"]
        DTC1["dtc"]
        DTC2["dtc -@"]
        DTS --> DTC1
        DTSO --> DTC2
    end
    subgraph STORE["Jetsonに保存"]
        DTB["元のDTB<br/>kernel-dtbパーティション<br/>または/boot/dtb/"]
        DTBO["オーバーレイのDTBO<br/>/boot/*.dtbo"]
    end
    subgraph BOOT["起動"]
        UEFI["UEFI／L4TLauncher<br/>extlinux.confを読む"]
        LIVE["統合したツリー<br/>カーネルに渡す"]
    end
    subgraph LINUX["Linux"]
        CORE["カーネルのOFコア<br/>デバイスを作る"]
        DRV["compatibleでドライバが結び付く<br/>pwm、spi、カメラセンサー"]
        NODES["デバイスノード<br/>/sys/class/pwm、/dev/spidev*、/dev/video*"]
        FS["/sys/firmware/devicetree/base<br/>読み取り専用の表示"]
    end
    DTC1 --> DTB
    DTC2 --> DTBO
    DTB --> UEFI
    DTBO -->|"起動時に適用"| UEFI
    UEFI --> LIVE --> CORE --> DRV --> NODES
    CORE -.-> FS
```

図は左から右へ読みます。ソースファイルを`dtc`でバイナリにコンパイルし、バイナリをJetsonに保存します。起動時にファームウェアが元のDTBを選んでオーバーレイを適用し、カーネルは統合された1つのツリーを受け取ります。カーネルは有効なノードごとにデバイスを作り、`compatible`の一覧が一致するドライバがそのデバイスに結び付いてデバイスノードを作ります。点線の矢印は表示用です。カーネルが実際に受け取ったツリーを読めますが、そこに書き込んでもハードウェアは変わりません。

実用的で最も小さいオーバーレイは、プロパティを1つ変えるだけのものです。

| 段階 | `pwm1`ノードの内容 |
|---|---|
| 元のDTB | `status = "disabled"`（ほかのプロパティは省略） |
| オーバーレイ | `&pwm1 { status = "okay"; };` |
| 統合したツリー | `status = "okay"`。ほかのプロパティは元のまま |

カーネルに見えるのは統合したツリーだけなので、PWMのデバイスが作られます。同じ変更を実際のコマンドで行う手順は[オフラインで統合する例](#例オーバーレイをオフラインで統合する)にあります。

主なポイント：

- **デバイスツリーはコードではなくデータです。** 既にあるドライバに、どんなハードウェアがあり、どう配線されているかを伝えます。ドライバがない問題は、デバイスツリーだけでは解決できません。
- **変更は次の起動から反映されます。** Jetsonでは、Linuxが起動する前にファームウェアがオーバーレイを統合します。カーネルにもオーバーレイを適用するAPIがありますが、これはドライバが使うもので、利用者向けのツールではありません。
- **オーバーレイは元のツリーを置き換えず、変更します。** ノードの追加、プロパティの追加・変更、`status`の設定ができます。1つの元のDTBといくつかの小さなオーバーレイの組み合わせのほうが、DTBを丸ごと何種類も持つより管理しやすくなります。

## 各コンポーネント

### ソース：DTSとDTSI

- **役割：** ハードウェアを読みやすい形で記述します。
- **実体：** テキストファイルです。Jetson向けのNVIDIAのソースは、Jetson Linuxのカーネルソースに含まれています（AGX Orin用のファイル名は`tegra234-`で始まります）。
- **実行環境：** ホストPC（またはJetson）でコンパイルするもので、実行はしません。
- **入力／出力：** 入力はハードウェアの設計、出力はコンパイル後のDTBです。
- **読み込み／呼び出し：** ボードの`.dts`がSoCやモジュールの`.dtsi`を`#include`で取り込み、そのノードをラベルで参照してボード固有の内容を埋めます。

カーネルのコーディングスタイル文書がすすめる形（`compatible`を最初、`status`を最後）の小さな例です：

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

ノード名`pwm@3280000`は、一般的な名前とユニットアドレス（`reg`の最初のアドレス）を組み合わせたものです。ここの値は説明用です。実際のアドレスや`compatible`の文字列はNVIDIAのソースから取ってください。

### コンパイラ：dtc

- **役割：** ソースとバイナリを相互に変換し、文法をチェックします。
- **実体：** `dtc`コマンドです（DebianやUbuntuでは`device-tree-compiler`パッケージ）。同じパッケージに`fdtdump`、`fdtget`、`fdtoverlay`も入っています。
- **実行環境：** ホストPCまたはJetson。
- **入力／出力：** DTSからDTBやDTBOへ。読むためにDTBからDTSへも変換できます。
- **読み込み／呼び出し：** 手で実行するか、カーネルのビルドが実行します。

```bash
dtc -I dts -O dtb -o board.dtb board.dts
```

```bash
dtc -I dtb -O dts -o readable.dts board.dtb
```

期待する結果：1つ目のコマンドで`board.dtb`ができ、2つ目で読める形の`readable.dts`ができます。逆変換したファイルではラベルが消え、参照はphandleの番号で表示されます。`dtc`は、文法上は正しくても怪しい構造に警告を出します。警告は読んでおくべきですが、出力は作られます。

オーバーレイでは`-@`が重要です。これを付けるとラベルを記録した`__symbols__`ノードが追加され、オーバーレイが`&pwm1`のように名前でノードを参照できます。カーネルのオーバーレイの文書によると、元のツリーを`-@`なしでコンパイルした場合、オーバーレイはラベルの代わりにフルパスを使う必要があります。

### オーバーレイ：DTBO

- **役割：** 元のツリーを作り直さずに一部を追加・変更します。
- **実体：** `/dts-v1/;`と`/plugin/;`で始まるソースファイルを、`dtc -@`で`.dtbo`にコンパイルしたものです。
- **実行環境：** Jetsonでは`/boot/`に置き、起動時のファームウェアが適用します。
- **入力／出力：** 入力は元のDTBとオーバーレイ、出力は統合したツリーです。
- **読み込み／呼び出し：** Jetsonでは、`jetson-io`か書き込み（flash）時の設定で、起動時のファームウェアに渡します（どちらも後で説明します）。

適用先の書き方は2通りあり、意味は同じです。1つはラベルを使う形で、元のツリーのどこにそのラベルがあっても使えるため、カーネルの文書はこちらをすすめています：

```dts
/dts-v1/;
/plugin/;

&pwm1 {
        status = "okay";
};
```

もう1つはフラグメントを明示する形で、NVIDIAの`jetson-io`の例はこちらを使っています：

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

`target-path`（または`target = <&label>`）が変更を適用する場所を示し、`__overlay__`の中身がそのノードに統合されます。`&label { };`の形は、`dtc`がフラグメントに変換する省略形です。

### Jetsonでの起動時の適用

- **役割：** Linuxが起動する前に、元のDTBを選んでオーバーレイを適用します。
- **実体：** NVIDIAのUEFIファームウェアと、そのブート用アプリケーションL4TLauncherです。`/boot/extlinux/extlinux.conf`を読みます。
- **実行環境：** カーネルより前に動く起動ファームウェア。
- **入力／出力：** 入力はDTBとDTBOの一覧、出力はカーネルに渡すツリーです。
- **読み込み／呼び出し：** 起動のたびに動きます。

Jetson Linux Developer Guideの*UEFI Adaptation*の章は、カーネル用DTBを次の順で選ぶとしています：

1. ルートファイルシステムの`/boot/extlinux/extlinux.conf`の`FDT`行が、使えるファイルを指していればそれを使う。
2. なければ、起動デバイスのA/Bの`kernel-dtb`パーティションにあるDTBを使う。
3. それもなければ、UEFI自身が使っているDTBを使う。

オーバーレイがツリーに入る経路は2つあります：

- **書き込み（flash）時：** `flash.sh`が使うボードの設定ファイルで、`OVERLAY_DTB_FILE`にオーバーレイを並べます。NVIDIAのカメラの例では、この方法で`tegra234-p3737-camera-dual-imx274-overlay.dtbo`を追加しています。オーバーレイに`board_config`ノード（ボードID、ODMデータ、ヒューズ情報）を入れると、条件に合うハードウェアだけに適用されます。
- **ルートファイルシステムから：** `jetson-io`が`.dtbo`を`/boot/`に書き、`extlinux.conf`に新しい起動エントリを追加します。以前のエントリは残るので、起動メニューから古い設定でも起動できます。JetPack 6では、起動エントリの`OVERLAYS`行にオーバーレイを並べます。L4TLauncherがそれを適用するのは、同じエントリが`FDT`でDTBを読み込んでいるときだけです。この最後の点はDeveloper Guideではなく、NVIDIAのフォーラムとOE4T（OpenEmbedded for Tegra）の文書によるものです。`jetson-io`を実行したあとで、自分の`extlinux.conf`を確認してください。

典型的なエントリは次のような形です（パスやファイル名はリリースで違います。実物の写しではなく説明用です）：

```text
LABEL JetsonIO
    MENU LABEL Custom Header Config
    LINUX /boot/Image
    FDT /boot/dtb/kernel_tegra234-p3737-0000+p3701-0005-nv.dtb
    INITRD /boot/initrd
    APPEND ${cbootargs} root=/dev/mmcblk0p1 rw rootwait
    OVERLAYS /boot/jetson-io-hdr40-user-custom.dtbo
```

### カーネル：デバイスとドライバ

- **役割：** 有効なノードをデバイスにし、ドライバを結び付けます。
- **実体：** カーネルのOpen Firmware（OF）コアと、各サブシステム（PWM、SPI、I2C、V4L2）です。
- **実行環境：** Linuxカーネル。
- **入力／出力：** 入力は統合したツリー、出力は結び付いたドライバとユーザー空間向けのデバイスノードです。
- **読み込み／呼び出し：** 起動時にカーネルがツリーをたどります。`status = "okay"`の（または`status`のない）ノードごとにデバイスを作り、照合表にそのノードの`compatible`の文字列のどれかを持つドライバがprobe（初期化）します。

たとえばPWMコントローラのノードを有効にすると、PWMドライバがprobeし、`/sys/class/pwm/pwmchipN`が現れます。ドライバがない場合やprobeに失敗した場合、ノードはツリーにあってもデバイスノードは現れません。理由は`dmesg`に出ます。

### 実際のツリーの表示：/sys/firmware/devicetree/base

- **役割：** オーバーレイ適用後に、カーネルが実際に受け取ったツリーを表示します。
- **実体：** 読み取り専用のディレクトリツリーで、ノードごとに1つのディレクトリ、プロパティごとに1つのファイルがあります。`/proc/device-tree`も同じ場所を指しています。
- **実行環境：** Linux（sysfs）。
- **読み込み／呼び出し：** 普通のツールで読むか、DTSに戻して読みます。

```bash
cat /sys/firmware/devicetree/base/compatible
```

```bash
dtc -I fs -O dts -o running.dts /sys/firmware/devicetree/base
```

期待する結果：1つ目のコマンドは、ボードの`compatible`の文字列をNUL文字で区切って表示します（画面ではつながって見えることがあります）。Developer Guideは、自作オーバーレイに書く値を調べるのにこれを使っています。2つ目のコマンドは、動いているツリー全体を`running.dts`に書き出します。オーバーレイが適用されたかを確かめる最も確実な方法です。

## jetson-ioで40ピンヘッダを設定する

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

期待する結果：1つ目の`fdtget`は`disabled`、2つ目は`okay`を表示します。`base.dts`を`-@`なしでコンパイルすると、オーバーレイが`pwm1`のラベルを見つけられず`fdtoverlay`が失敗します。これがdtcの節で説明したラベルの問題です。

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
