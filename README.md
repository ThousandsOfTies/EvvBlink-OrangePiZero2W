# EvvBlink-OrangePiZero2W

Orange Pi Zero 2W で外付け LED を500 msごとに反転します。ボタンを押すたびに125 msと500 msを切り替え、押し続けても切り替えは1回です。

共通アプリ [evv-app-blink](https://github.com/ThousandsOfTies/evv-app-blink)、基板 [gar-board-orangepi-zero2w](https://github.com/ThousandsOfTies/gar-board-orangepi-zero2w)、Web Bridge [gar-tools](https://github.com/ThousandsOfTies/gar-tools) をそれぞれ `sources/app`、`sources/board`、`sources/tools` に固定しています。[EvvBlink-RPI5](https://github.com/ThousandsOfTies/EvvBlink-RPI5) と同じ Linux GPIO v2 の構成です。

## ビルド

Linux または WSL で Python 3.11 以上、[EmbeddedWorkbench](https://github.com/ThousandsOfTies/EmbeddedWorkbench)、aarch64-linux-gnu-g++ と静的リンク用ライブラリを用意します。

```sh
git clone --recurse-submodules https://github.com/ThousandsOfTies/EvvBlink-OrangePiZero2W.git
cd EvvBlink-OrangePiZero2W
evv product validate
evv product build
evv product build --for simulation
(cd .evv && sha256sum -c SHA256SUMS)
```

どちらのビルドも同じソースから静的リンクした ARM64 ELF `.evv/blink` を生成します。シミュレーション用だけでもビルドできます。

## 仮想GPIO

ARM64 Linux の専用環境で aiohttp、gpio-sim、マウント済みの configfs を用意し、仮想GPIOを作成できる権限で実行します。他のEVV仮想デバイスとの同時起動はできません。

```sh
evv product sim start
evv product sim test
evv product sim stop
```

起動中は [WebPanel](http://127.0.0.1:8802/) のボタンで操作できます。テストはLED反転回数と長押し動作を調べます。

## 実機での確認（未検証）

電源を切り、40ピンヘッダーの**物理番号**で接続します。ボタンは29番とGNDの間、LEDは31番から330 Ωの抵抗を経てアノードへ、カソードはGNDへ接続します。GNDには30番を使えます。ボタンは内部プルアップを使います。配線表は `hardware/connections.csv` です。

Armbian Debian 13 の既存プロファイルを使用。既定は `/dev/gpiochip1`、ラベル `300b000.pinctrl`、ボタンはオフセット256、LEDは271。ラベルの異なるチップでは起動しません。

`gpiodetect` と `gpioinfo` で対象端子が空いていることとチップを確認します。Linux GPIO v2、内部プルアップ対応とデバイスへのアクセス権が必要です。`.evv/blink` と `.evv/SHA256SUMS` を同じディレクトリへ転送し、そこで `sha256sum -c SHA256SUMS` 後に `./blink` を実行します。チップ番号が異なる場合は `./blink --gpiochip /dev/gpiochipN` の N を置き換えます。
