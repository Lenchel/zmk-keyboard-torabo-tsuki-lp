
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

* _centralがついているuf2をトラックボールがついている方に、_peripheralを反対側に書き込んでください
* キーマップはkeymap-editorおよびzmk-studioで編集できます

ハードウェア、入力経路、Dynamic Settingsのsnippet構成は
[snippets/README.md](snippets/README.md)を参照してください。





ーーーーーー
torabo-tsuki LP（nemu-link版）カスタマイズ完全ガイド


構成概要

• ベース機種：torabo-tsuki LP（右手トラックボール・Mレイアウト）

• 通信方式：nemu-link（ドングル 2.4GHz接続 ＆ 右手USB接続の両対応）

• 追加ハードウェア：高分解能ダイヤルモジュール（左手側・31番キー位置 / 6ピンFPCケーブル接続）

• 主なカスタマイズ内容：

	1. 高分解能ダイヤルの回転割り当て（Layer 0：縦スクロール反転・1/8速度、Layer 1：横スクロール・1/8速度、Layer 5：ズーム）
  	2. ダイヤル押し込み（P0.19）を左手側31番キー（RC(3,6)）として認識
	3. 電源ON・復帰時の2.4GHz（ドングル）直結起動と、ディープスリープ実質無効化による即座のキー復帰
	4. ZMK本体のHIDメタデータ検証拡張による、Web設定画面からの LANG1（かな）・LANG2（英数）直接割り当て

1. ZMK本体リポジトリ（フォーク先）の変更

  Web設定画面（Dynamic Settings / ZMK Studio）で LANG1（0x90）と LANG2（0x91）を保存する際の「behavior parameterがmetadataの条件に合いません」エラーを解消するための変更です。

  対象リポジトリ・ブランチ

  ■ sekigon-gonnoc/zmk のフォーク先（ブランチ：v0.4+nemu-link）
      app/src/behaviors/behavior.c（または app/src/behavior.c）

   • validate_hid_usage 関数内の case HID_USAGE_KEY: に、LANG1 〜 LANG9 を許可する条件を追加します。

    case HID_USAGE_KEY:
        if (usage_id == 0 ||
            (usage_id > ZMK_HID_KEYBOARD_NKRO_MAX_USAGE &&
             (usage_id < HID_USAGE_KEY_KEYBOARD_LANG1 || usage_id > HID_USAGE_KEY_KEYBOARD_LANG9) &&
             usage_id < HID_USAGE_KEY_KEYBOARD_LEFTCONTROL) ||
            usage_id > HID_USAGE_KEY_KEYBOARD_RIGHT_GUI) {
            return -EINVAL;
        }
        break;


2. キーボードリポジトリ（zmk-keyboard-torabo-tsuki-lp）の変更

2-1. config/west.yml

  ■ zmk プロジェクトの url を、上記1で修正したご自身のフォーク先リポジトリに向けます。

    yaml
      projects:
        - name: zmk
          url: https://github.com【あなたのGitHubユーザー名】/zmk
          revision: v0.4+nemu-link
          import: app/west.yml

2-2. build.yaml

  ■ 右手側（セントラル）・左手側（ペリフェラル）・ドングル側で高分解能ダイヤルスニペットを有効化。
  ■ 左右両方の cmake-args に -DCONFIG_ZMK_NEMU_LINK_BOOT_ESB=y を追加し、電源ON・復帰直後から2.4GHz（ドングル）で接続するように設定。

    yaml
    include:
      #
      # 右トラボ構成
      #
      - board: bmp_boost
        shield: torabo_tsuki_lp_left
        snippet: >-
          studio-rpc-usb-uart
          hardware-hires-dial input-path-hires-dial-send-from-left
        cmake-args: >-
          -DCONFIG_ZMK_NEMU_LINK_PERIPHERAL_ID=0
          -DCONFIG_ZMK_NEMU_LINK_BOOT_ESB=y
        artifact-name: torabo_tsuki_lp_left_peripheral_nemu_link

      - board: bmp_boost
        shield: torabo_tsuki_lp_right
        snippet: >-
          studio-rpc-usb-uart split-central dynamic-settings
          hardware-trackball input-path-trackball-local-right settings-trackball-right settings-paw3222-right
          input-path-hires-dial-receive-from-left
          settings-hires-dial-left
        cmake-args: >-
          -DCONFIG_ZMK_NEMU_LINK_PERIPHERAL_ID=1
          -DCONFIG_ZMK_SPLIT_ROLE_CENTRAL=y
          -DCONFIG_ZMK_NEMU_LINK_BOOT_ESB=y
        artifact-name: torabo_tsuki_lp_right_central_nemu_link

      - board: nemu-link-dongle
        snippet: >-
          studio-rpc-usb-uart dynamic-settings
          input-path-trackball-receive-from-right settings-trackball-right
          input-path-hires-dial-receive-from-left
          settings-hires-dial-left
        artifact-name: torabo_tsuki_lp_nemu_link_dongle_right_trackball

2-3. boards/shields/torabo_tsuki_lp/torabo_tsuki_lp_left.conf ＆ torabo_tsuki_lp_right.conf

  ■ 手動追記していた CONFIG_ZMK_HIRES_DIAL... 系と CONFIG_ZMK_HID_REPORT_TYPE_NKRO=y は削除（標準HKROを維持）。
　
 
  ■ CONFIG_ZMK_IDLE_SLEEP_TIMEOUT を 2000000000（約23.1日）に設定し、ディープスリープ移行による左手側の復帰不能を防止（30秒後のアイドル状態による省電力は維持）。
 
  
  ■ DYNAMIC SETTINGの有効化(comboの設定数を20、マクロの設定数を8に指定)
 
  
  ■ nemu-linkの無線強度の強化

    conf
    CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=2000000000
    CONFIG_ZMK_DYNAMIC_SETTINGS=y
    CONFIG_ZMK_DYNAMIC_MACRO=y
    CONFIG_ZMK_DYNAMIC_COMBO=y
    CONFIG_ZMK_DYNAMIC_TAP_DANCE=y
    CONFIG_ZMK_DYNAMIC_COMBO_MAX_SLOTS=20
    CONFIG_ZMK_DYNAMIC_MACRO_MAX_SLOTS=8
    CONFIG_ZMK_NEMU_LINK_TX_POWER_PLUS_8=y

2-4. config/torabo_tsuki_lp.keymap（新規作成）

  ■ 左手側・右手側の両方で共通の keymap.keymap を読み込みつつ、左手側ビルド時にも hires_dial.dtsi がインクルードされるように定義します。

    dts
    #define TORABO_TSUKI_LP_INPUT_HIRES_DIAL
    #include "keymap.keymap"

2-5. config/keymap.keymap（後半のセンサー割り当て部分）

    hires_dial を sensor-index 0（1番目）として各レイヤーに割り当てます。
    dts
    #if defined(TORABO_TSUKI_LP_INPUT_HIRES_DIAL)
    &none {
        #sensor-binding-cells = <0>;
    };

    /* Layer 0：縦スクロール（分母8で1/8速度・分子(-1)で上下反転） */
    &{/keymap/layer_0} {
        sensor-bindings = <&hires_dial_scroll 8 (-1)>;
    };

    /* Layer 1：横スクロール（分母8で1/8速度） */
    &{/keymap/layer_1} {
        sensor-bindings = <&hires_dial_hscroll 8 1>;
    };

    &{/keymap/layer_2} {
        sensor-bindings = <&none>;
    };

    &{/keymap/layer_3} {
        sensor-bindings = <&none>;
    };

    &{/keymap/layer_4} {
        sensor-bindings = <&none>;
    };

    /* Layer 5：ズーム（Web設定画面でズーム動作を割り当て） */
    &{/keymap/layer_5} {
        sensor-bindings = <&none>;
    };

    &{/keymap/layer_6} {
        sensor-bindings = <&none>;
    };
    #endif

2-6. boards/shields/torabo_tsuki_lp/torabo_tsuki_lp_encoder_sources.dtsi

  ■ dynamic-settings のスキーマ生成およびリンカエラーを回避するため、pointer_encoder_x を無効化し、hires_dial_source の sensor-index を 0 に設定します（リンカシンボル維持のため pointer_encoder_y は有効のまま残します）。

    dts
    #include "torabo_tsuki_lp_keymap_sensors.dtsi"

    / {
        dynamic_encoder_behavior: dynamic_encoder_behavior {
            compatible = "sekigon,dynamic-behavior-runtime-encoder";
            #binding-cells = <0>;
        };

    pointer_encoder_x: pointer_encoder_x {
        compatible = "sekigon,dynamic-encoder-source";
        source-name = "pointer-x";
        label = "Pointer X";
        sensor = <&pointer_encoder_sensor_x>;
        sensor-index = <0>;
        input-mode = "tick";
        target-role = "keyboard-left";
        status = "disabled";
    };

    pointer_encoder_y: pointer_encoder_y {
        compatible = "sekigon,dynamic-encoder-source";
        source-name = "pointer-y";
        label = "Pointer Y";
        sensor = <&pointer_encoder_sensor_y>;
        sensor-index = <1>;
        input-mode = "tick";
        target-role = "keyboard-left";
    };

    #if defined(TORABO_TSUKI_LP_DYNAMIC_HIRES_DIAL_SETTINGS)
        hires_dial_source: hires_dial_source {
            compatible = "sekigon,hires-dial-source";
            source-name = "hires-dial";
            label = "HIRES Dial";
            sensor = <&dynamic_hires_dial_sensor>;
            sensor-index = <0>;
            input-unit = "microdegree";
    #if defined(TORABO_TSUKI_LP_HIRES_DIAL_RIGHT)
            target-role = "keyboard-right";
    #else
            target-role = "keyboard-left";
    #endif
        };
    #endif
    };

2-7. boards/shields/torabo_tsuki_lp/torabo_tsuki_lp_keymap_sensors.dtsi

■ sensor-index の番号（0番目：hires_dial、1番目：pointer_encoder_y）と一致するよう、sensors 配列の並び順を変更します。

    dts
    #ifndef TORABO_TSUKI_LP_KEYMAP_SENSORS_DTSI
    #define TORABO_TSUKI_LP_KEYMAP_SENSORS_DTSI

    / {
        pointer_encoder_sensor_x: pointer_encoder_sensor_x {
            status = "disabled";
        };

        pointer_encoder_sensor_y: pointer_encoder_sensor_y {
            status = "disabled";
        };

        keymap_sensors: sensors {
            compatible = "zmk,keymap-sensors";
    #if defined(TORABO_TSUKI_LP_INPUT_HIRES_DIAL)
            sensors = <&dynamic_hires_dial_sensor &pointer_encoder_sensor_y &pointer_encoder_sensor_x>;
            triggers-per-rotation = <20>;
    #else
            sensors = <&pointer_encoder_sensor_x &pointer_encoder_sensor_y>;
            triggers-per-rotation = <1>;
    #endif
        };
    };

    #endif

2-8. snippets/hires-dial/hardware-hires-dial/hardware-hires-dial.overlay

  ■ ダイヤルのプッシュスイッチ（P0.19）を左手側31番キーの座標（row-offset = <3>; col-offset = <6>;）へマッピング。

  ■ chosen と各 physical_layout（S / M / L）の kscan を &kscan_hires_dial_composite に切り替え。

    dts
    #include <zephyr/dt-bindings/gpio/gpio.h>
    #include <zephyr/dt-bindings/i2c/i2c.h>
    #include <zephyr/dt-bindings/input/input-event-codes.h>
    #include <zephyr/dt-bindings/gpio/nordic-nrf-gpio.h>
    #include "../../../boards/shields/torabo_tsuki_lp/torabo_tsuki_lp_keymap_sensors.dtsi"

    / {
        chosen {
            zmk,kscan = &kscan_hires_dial_composite;
        };

        hires_dial_button_kscan: hires_dial_button_kscan {
            compatible = "zmk,kscan-gpio-direct";
            input-gpios = <&gpio0 19 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>;
            wakeup-source;
        };

        kscan_hires_dial_composite: kscan_hires_dial_composite {
            compatible = "zmk,kscan-composite";
            rows = <6>;
            columns = <7>;

            matrix {
                kscan = <&kscan0>;
                col-offset = <TORABO_TSUKI_LP_MATRIX_COL_OFFSET>;
            };

            dial-button {
                kscan = <&hires_dial_button_kscan>;
                row-offset = <3>;
                col-offset = <6>;
            };
        };
    };

    &i2c0 {
        status = "okay";
        compatible = "nordic,nrf-twim";
        pinctrl-0 = <&i2c0_default>;
        pinctrl-1 = <&i2c0_sleep>;
        pinctrl-names = "default", "sleep";
        clock-frequency = <I2C_BITRATE_FAST>;

        hires_dial: dynamic_hires_dial_sensor: hires_dial@75 {
            status = "okay";
            compatible = "sekigon,hires-dial";
            reg = <0x75>;
            res-cpi = <1275>;
            counts-per-revolution = <1275>;
            motion-read-interval-ms = <8>;
            motion-gpios = <&gpio0 20 (GPIO_ACTIVE_LOW | GPIO_PULL_UP)>;
            power-gpios = <&gpio0 8 (GPIO_ACTIVE_HIGH | NRF_GPIO_DRIVE_H0H1)>;
            sleep1-enable;
            sleep2-enable;
        };
    };

    &hires_dial_encoder {
        sensor = <&hires_dial>;
    };

    &hires_dial_scroll {
        sensor = <&hires_dial>;
    };

    &hires_dial_hscroll {
        sensor = <&hires_dial>;
    };

    &hires_dial_radial_controller {
        sensor = <&hires_dial>;
    };

    &physical_layout_s {
        kscan = <&kscan_hires_dial_composite>;
    };

    &physical_layout_m {
        kscan = <&kscan_hires_dial_composite>;
    };

    &physical_layout_l {
        kscan = <&kscan_hires_dial_composite>;
    };

2-9. boards/shields/torabo_tsuki_lp/torabo_tsuki_lp_behaviors.dtsi

  ■ Combo 19（combo_slot18）と Combo 20（combo_slot19）に、それぞれ D + F（15, 16）での LANG2（英数）、J + K（19, 20）での LANG1（かな）を定義します。

    dts
    /* UI Combo 19: pos 15, 16 (D + F) -> LANG2 (英数) */
    combo_slot18: combo_slot18 {
        compatible = "sekigon,dynamic-combo-slot";
        slot-index = <18>;
    // target-role = "keyboard-left";
        default-key-positions = <15 16>;
        default-timeout-ms = <40>;
        default-layer-mask = <0>;
        default-binding = <&kp LANG2>;
        default-release-mode = <0>;
    };

    /* UI Combo 20: pos 19, 20 (J + K) -> LANG1 (かな) */
    combo_slot19: combo_slot19 {
        compatible = "sekigon,dynamic-combo-slot";
        slot-index = <19>;
    // target-role = "keyboard-left";
        default-key-positions = <19 20>;
        default-timeout-ms = <40>;
        default-layer-mask = <0>;
        default-binding = <&kp LANG1>;
        default-release-mode = <0>;
    };
