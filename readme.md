`quantum/via.c` and `quantum/via.h` are modified to support signalrgb*

install
https://msys.qmk.fm fw compiler
https://qmk.fm/toolbox fw flasher

`qmk setup`

https://config.qmk.fm/#/gmmk/pro/rev1/iso/LAYOUT

`qmk json2c file.json keymap.c`

add in `encoder_map` (1 for each layer)
```
    [0] = { ENCODER_CCW_CW(KC_VOLD, KC_VOLU) },
    [1] = { ENCODER_CCW_CW(KC_VOLD, KC_VOLU) }
```

`mv keymap.c gmmk/pro/rev1/iso/keymaps/sboldrini/keymap.c`

check that sboldrini is listed with
`qmk list-keymaps -kb gmmk/pro/rev1/iso`

compile the firmware bin
`qmk compile -km sboldrini -kb gmmk/pro/rev1/iso`

qmk toolbox
esc + connect usb

flash



















*
https://www.reddit.com/r/SignalRGB/comments/wjwzy0/custom_qmk_support/

In quantum/via.h

https://gitlab.com/signalrgb/qmk_firmware/-/blob/6fd22ad479d2229339872ff2481220343e2cba56/quantum/via.h

enum via_command_id {
id_get_protocol_version                 = 0x01, // always 0x01
id_get_keyboard_value                   = 0x02,
id_set_keyboard_value                   = 0x03,
id_dynamic_keymap_get_keycode           = 0x04,
id_dynamic_keymap_set_keycode           = 0x05,
id_dynamic_keymap_reset                 = 0x06,
id_lighting_set_value                   = 0x07,
id_lighting_get_value                   = 0x08,
id_lighting_save                        = 0x09,
id_eeprom_reset                         = 0x0A,
id_bootloader_jump                      = 0x0B,
id_dynamic_keymap_macro_get_count       = 0x0C,
id_dynamic_keymap_macro_get_buffer_size = 0x0D,
id_dynamic_keymap_macro_get_buffer      = 0x0E,
id_dynamic_keymap_macro_set_buffer      = 0x0F,
id_dynamic_keymap_macro_reset           = 0x10,
id_dynamic_keymap_get_layer_count       = 0x11,
id_dynamic_keymap_get_buffer            = 0x12,
id_dynamic_keymap_set_buffer            = 0x13,
id_signalrgb_qmk_version                = 0x21,
id_signalrgb_protocol_version           = 0x22,
id_signalrgb_unique_identifier          = 0x23,
id_signalrgb_stream_leds                = 0x24,
id_signalrgb_effect_enable              = 0x25,
id_signalrgb_effect_disable             = 0x26,
id_signalrgb_get_total_leds             = 0x27,
id_signalrgb_get_firmware_type          = 0x28,
id_unhandled                            = 0xFF,
};

enum signalrgb_responses {
PROTOCOL_VERSION_BYTE_1 = 1,
PROTOCOL_VERSION_BYTE_2 = 0,
PROTOCOL_VERSION_BYTE_3 = 2,
QMK_VERSION_BYTE_1 = 0,
QMK_VERSION_BYTE_2 = 17,
QMK_VERSION_BYTE_3 = 5,
DEVICE_UNIQUE_IDENTIFIER_BYTE_1 = 0,
DEVICE_UNIQUE_IDENTIFIER_BYTE_2 = 0,
DEVICE_UNIQUE_IDENTIFIER_BYTE_3 = 0,
FIRMWARE_TYPE_BYTE = 2, 
DEVICE_ERROR_LEDS = 254,
}; ...

In quantum/via.c

https://gitlab.com/signalrgb/qmk_firmware/-/blob/6fd22ad479d2229339872ff2481220343e2cba56/quantum/via.c

...
 uint8_t packet[32];
void get_qmk_version(void) //Grab the QMK Version { packet[0] = id_signalrgb_qmk_version; packet[1] = QMK_VERSION_BYTE_1; packet[2] = QMK_VERSION_BYTE_2; packet[3] = QMK_VERSION_BYTE_3;

    raw_hid_send(packet, 32);
}

void get_signalrgb_protocol_version(void) //Grab what version of the SignalRGB protocol a keyboard is running { packet[0] = id_signalrgb_protocol_version; packet[1] = PROTOCOL_VERSION_BYTE_1; packet[2] = PROTOCOL_VERSION_BYTE_2; packet[3] = PROTOCOL_VERSION_BYTE_3;

    raw_hid_send(packet, 32);
}

void get_unique_identifier(void) //Grab the unique identifier for each specific model of keyboard. { packet[0] = id_signalrgb_unique_identifier; packet[1] = DEVICE_UNIQUE_IDENTIFIER_BYTE_1; packet[2] = DEVICE_UNIQUE_IDENTIFIER_BYTE_2; packet[3] = DEVICE_UNIQUE_IDENTIFIER_BYTE_3;

    raw_hid_send(packet, 32);
}

void led_streaming(uint8_t *data) //Stream data from HID Packets to Keyboard. { uint8_t index = data[1]; uint8_t numberofleds = data[2];

if(numberofleds >= 10)
{
    packet[1] = DEVICE_ERROR_LEDS;
    raw_hid_send(packet,32);
    return; 
} 

for (uint8_t i = 0; i < numberofleds; i++)
{
  uint8_t offset = (i * 3) + 3;
  uint8_t  r = data[offset];
  uint8_t  g = data[offset + 1];
  uint8_t  b = data[offset + 2];

  rgb_matrix_set_color(index + i, r, g, b);
 }
}

void signalrgb_mode_enable(void) { rgb_matrix_mode_noeeprom(RGB_MATRIX_SIGNALRGB); //Set RGB Matrix to SignalRGB Compatible Mode }

void signalrgb_mode_disable(void) { rgb_matrix_reload_from_eeprom(); //Reloading last effect from eeprom }

void get_total_leds(void)//Grab total number of leds that a board has. { packet[0] = id_signalrgb_get_total_leds; packet[1] = DRIVER_LED_TOTAL;

raw_hid_send(packet, 32);
}

void get_firmware_type(void) //Grab which fork of qmk a board is running. { packet[0] = id_signalrgb_get_firmware_type; packet[1] = FIRMWARE_TYPE_BYTE;

raw_hid_send(packet, 32);
}

...     


  
        case id_signalrgb_qmk_version:
       
    get_qmk_version();

    break;
    case id_signalrgb_protocol_version:

    get_signalrgb_protocol_version();

    break;
    case id_signalrgb_unique_identifier:

    get_unique_identifier();

    break;
    case id_signalrgb_stream_leds: 

    led_streaming(data);

    break;

    case id_signalrgb_effect_enable: 

    signalrgb_mode_enable();

    break;

    case id_signalrgb_effect_disable: 

    signalrgb_mode_disable();

    break;

    case id_signalrgb_get_total_leds:

    get_total_leds();

    break;

    case id_signalrgb_get_firmware_type:

    get_firmware_type();

    break;

    default: {
    // The command ID is not known
    // Return the unhandled state
     *command_id = id_unhandled;
    break;
    }
}
...

and RGB_MATRIX_SIGNALRGB in

https://gitlab.com/signalrgb/qmk_firmware/-/blob/6fd22ad479d2229339872ff2481220343e2cba56/quantum/rgb_matrix/animations/signalrgb_anim.h

https://gitlab.com/signalrgb/qmk_firmware/-/blob/6fd22ad479d2229339872ff2481220343e2cba56/quantum/rgb_matrix/animations/rgb_matrix_effects.inc















# Quantum Mechanical Keyboard Firmware

[![Current Version](https://img.shields.io/github/tag/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/tags)
[![Discord](https://img.shields.io/discord/440868230475677696.svg)](https://discord.gg/Uq7gcHh)
[![Docs Status](https://img.shields.io/badge/docs-ready-orange.svg)](https://docs.qmk.fm)
[![GitHub contributors](https://img.shields.io/github/contributors/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/pulse/monthly)
[![GitHub forks](https://img.shields.io/github/forks/qmk/qmk_firmware.svg?style=social&label=Fork)](https://github.com/qmk/qmk_firmware/)

This is a keyboard firmware based on the [tmk\_keyboard firmware](https://github.com/tmk/tmk_keyboard) with some useful features for Atmel AVR and ARM controllers, and more specifically, the [OLKB product line](https://olkb.com), the [ErgoDox EZ](https://ergodox-ez.com) keyboard, and the [Clueboard product line](https://clueboard.co).

## Documentation

* [See the official documentation on docs.qmk.fm](https://docs.qmk.fm)

The docs are powered by [Docsify](https://docsify.js.org/) and hosted on [GitHub](/docs/). They are also viewable offline; see [Previewing the Documentation](https://docs.qmk.fm/#/contributing?id=previewing-the-documentation) for more details.

You can request changes by making a fork and opening a [pull request](https://github.com/qmk/qmk_firmware/pulls), or by clicking the "Edit this page" link at the bottom of any page.

## Supported Keyboards

* [Planck](/keyboards/planck/)
* [Preonic](/keyboards/preonic/)
* [ErgoDox EZ](/keyboards/ergodox_ez/)
* [Clueboard](/keyboards/clueboard/)
* [Cluepad](/keyboards/clueboard/17/)
* [Atreus](/keyboards/atreus/)

The project also includes community support for [lots of other keyboards](/keyboards/).

## Maintainers

QMK is developed and maintained by Jack Humbert of OLKB with contributions from the community, and of course, [Hasu](https://github.com/tmk). The OLKB product firmwares are maintained by [Jack Humbert](https://github.com/jackhumbert), the Ergodox EZ by [ZSA Technology Labs](https://github.com/zsa), the Clueboard by [Zach White](https://github.com/skullydazed), and the Atreus by [Phil Hagelberg](https://github.com/technomancy).

## Official Website

[qmk.fm](https://qmk.fm) is the official website of QMK, where you can find links to this page, the documentation, and the keyboards supported by QMK.
