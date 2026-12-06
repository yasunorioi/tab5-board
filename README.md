# tab5-board

**M5Stack Tab5 (ESP32-P4) の表示/基板 bring-up 層を共有する ESP-IDF コンポーネント。**

`tab5-caster` と `tab5-client` が**バイト一致でコピペしていた**ハードウェア bring-up 層を
1 か所に集約したもの。ディスプレイ初期化まわりの修正を両アプリに二重メンテしなくて済む。

## 含むもの

| ファイル | 役割 |
|---|---|
| `board_power.c/.h` | 基板電源・I2C(i2c_master)初期化 |
| `display.c/.h` | MIPI-DSI ディスプレイ初期化・パネル操作 |
| `tab5_ili9881c_init.c/.h` | Tab5 5" パネル(ILI9881C)の vendor init テーブル |
| `esp_lcd_st7123.c/.h` + `tab5_st7123_init.c/.h` | ST7123 タッチコントローラ init |

受信機ロジック(NMEA / NTRIP / mosaic 設定)、各アプリ固有の表示(status_screen・各 *_view)、
caster(rtcm_sink / upstream)などは**各アプリの `main/` に残る**。ここはハード bring-up のみ。

> `gnss_view` は両アプリで一致しているが `nmea_source`(アプリ間で実装が乖離)に依存するため、
> 現状このコンポーネントには含めない。`nmea_source` の正本化後に `tab5-gnss-ui` 等として切り出す候補。

## 使い方

各アプリの `main/idf_component.yml` に git 依存として追加:

```yaml
dependencies:
  tab5-board:
    git: https://github.com/yasunorioi/tab5-board.git
```

`main/` 側からは従来どおり `#include "display.h"` / `"board_power.h"` で参照でき、
これらのソースは main の SRCS から外す(コンポーネント側でビルドされる)。
managed 依存の `esp_lcd_ili9881c` はこのコンポーネント経由で transitively に解決される。

ターゲット: ESP32-P4 / ESP-IDF 5.4+。

## ライセンス

MIT。
