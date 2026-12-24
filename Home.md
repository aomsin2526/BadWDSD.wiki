# TODO
- Implement SB mode on pico, forward everything from usb to SB. with 576000 baud if possible
- Stagexldr_emmc -> Stagexldr, keep Stage0/0b_emmc name
- Remove old Stagexldr_emmc_rescue code, implement new one with pc software side as hw flasher, share code as Stagexldr but with macro RESCUE_ENABLED
- Core0_Thread_x32_Stage0_emmc_on_nor -> Core0_Thread_x32_Stage0_nor_stagexldr
- Beware of USB CDC baud setting
- Stagexldr_critical_nor.c
- qcfw_rescue.crc32, contains CoreOS_2.bin crc
- Sb_TxWait before stagexldr upload
- Dump hdd key automatically if not dumped yet

# Changelog
- Fix enter safe mode regression on NOR + SB UART

# Stagex notes
- When running directly on NOR, function alignment must be 8 because of data embedded inside HW_Init()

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
- 0x3011 = nobd_toggle_flag (0x1 = on, qcfw only)
- 0x3012 = dex_spoof_flag (0x1 = force disable)
- 0x3013 = lv0ldr region dump status (0x27 = dumped to bottom, other values = force dump)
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
- 0x30c8 - 0x30cb = lv0ldr region crc32