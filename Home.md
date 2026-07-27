# TODO
- eMMC support
- uf2 version check
- No longer triple beep on qCFW, console power LED will blink briefly
- Support LITE mode on 4.84 DEX HFW
- Reinstall HFW only ONCE then try again
- Reset request_os_bank_indicator (qCFW installer)
- PS2 fan control lv1 patches
- No longer spoof ps2 bc flags in cobra
- (Stagex) Always force HW_Init and better SLE disable code
- qCFW tm fix strstr -> strncmp, remove ~/
- powersw multiple times to fix 3000 problem
- remove rxFn from Uart_Init
- exit FSM every 5 boots (need new disable_erase_standby_bank_hash_and_disable_fsm patch!)
- Set recovery mode flag (using request to be set by stagex) during qCFW install, unset if succeed.
- Enter/exit FSM through syscon eeprom toggle
- Detect true dex from eid, don't spoof tid and block pup install if true dex
- Do something about installer 0xf31000 bug, now Stagex_aux.bin is limited to 64KiB (0x10000) until this bug is fixed
- Change max CoreOS.bin size to 0x6FFFF0 (for NAND/eMMC!!) in installer!!!
- When switch bank request on emmc, also store CoreOS size and crc32 on sc eeprom of both bank, and handled by stagexldr.
- Erase and write emmc should be blocked when lv1 is running
- crc32 can be 0
- During emmc access, eieio before and after cmd!
- is_emmc, use sc eeprom value instead, set by modchip
- In qCFW installer, no longer buf = malloc(burst_size) anymore. Use buf[sector_size] instead.
- No more disable cobra/syscalls

# Cobra porting notes (intended for 4.93)
- lv2 stage0 change for lite/load usb mode
- lv2 peek/poke base address is not always 0x8000000
- appldr hvcall hook
- Disable .bak rename for cobra payload
- ps3swu hook for nobd/bt
- no more ps2 bc spoof

# SC EEPROM
- 0x3000 = qcfw_lite_flag
- 0x3001 = shadow_os_bank_indicator
- 0x3002 = request_os_bank_indicator
- 0x3003 = hdd_key_dumper_flag
- 0x3004 = fsm_counter
- 0x3005 = fsm_toggle_flag
- 0x3006 = stagex_debug_flag
- 0x3007 = flash_type
- 0x3008 - 0x300b = ros0 crc32
- 0x300c - 0x300f = ros1 crc32
- 0x3020 - 0x303f = ata_data_key
- 0x3040 - 0x305f = ata_tweak_key
- 0x3060 - 0x307f = encdec_data_key
- 0x3080 - 0x309f = encdec_tweak_key