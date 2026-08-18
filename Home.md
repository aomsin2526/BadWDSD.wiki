# TODO
- eMMC support
- Remove useless section in readme
- NoBD patch toggle in xmb
- Choose stagex/aux offset with 0x20000 alignment next time (NOR) (sector size)
- Move stagex to elsewhere (NOR), Adjust .crc32 file size to break old installer, keep old modchip working (modchip v2)
- Stagex.bin -> 0xF21000 (60KiB) (nor)
- Stagex_aux.bin -> 0xF30000 (64KiB) (nor)
- Dump nor/emmc option, option to copy encrypted lv0ldr to elsewhere on emmc
- Stagex.bin -> 0xA1000 (60KiB) (emmc)
- Stagex_aux.bin -> 0xB0000 (64KiB) (emmc)
- Can SYSROM be read on emmc?
- Downgrade limit remove?
- Add dump flash to hen xai plugin
- Dynamic allocated sc_puts_buf

# Cobra porting notes (intended for 4.93)
- lv2 stage0 change for lite/load usb mode
- lv2 peek/poke base address is not always 0x8000000
- appldr hvcall hook
- Disable .bak rename for cobra payload
- ps3swu hook for nobd/bt

# SC EEPROM
- 0x3000 = qcfw_lite_flag
- 0x3001 = shadow_os_bank_indicator (0x1 = ros0, 0x2 = ros1, 0xff = Stagex never run)
- 0x3002 = request_os_bank_indicator (0x1 = ros0, 0x2 = ros1, 0x3 = emmc force ros0, 0x4 = emmc force ros1) When forced crc32 of that slot must be set to 0xb58dfaef (ros0), 0xe98a221e (ros1). Will reset to 0xffffffff after apply. Don't implement in .uf2 yet until necessary.
- 0x3003 = hdd_key_dumper_flag
- 0x3004 = fsm_counter
- 0x3005 = fsm_toggle_flag
- 0x3006 = stagex_debug_flag
- 0x3007 = flash_type
- 0x3008 - 0x300b = ros0 crc32
- 0x300c - 0x300f = ros1 crc32
- 0x3010 = modchip_version
- 0x3011 = nobd_toggle_flag
- 0x3020 - 0x303f = ata_data_key
- 0x3040 - 0x305f = ata_tweak_key
- 0x3060 - 0x307f = encdec_data_key
- 0x3080 - 0x309f = encdec_tweak_key
- 0x30a0 - 0x30a3 = stagex_size
- 0x30a4 - 0x30a7 = stagex_crc32
- 0x30a8 - 0x30ab = stagex_aux_size
- 0x30ac - 0x30af = stagex_aux_crc32
- 0x30b0 - 0x30b3 = stagex_size bak
- 0x30b4 - 0x30b7 = stagex_crc32 bak
- 0x30b8 - 0x30bb = stagex_aux_size bak
- 0x30bc - 0x30bf = stagex_aux_crc32 bak
- 0x30c0 - 0x30c3 = ros0 crc32 bak
- 0x30c4 - 0x30c7 = ros1 crc32 bak