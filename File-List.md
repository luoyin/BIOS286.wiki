##1. File List##
* orgs.asm
  * A1, CONF_TBL, CRT_CHAR_GEN, D1, D2A, DISK_BASE
  * DUMMY_RETURN, E101, E102, E103, E104, E105, E106
  * E107, E108, E109, E161, E162, E163, E164, E201
  * E202, E203, EZ03, EZ03, E301, E302, E303, E304
  * E401, E501, E601, E602, F1780, F1781, F1790, F3A
  * F3D, F3D1, RD_TBL, FLOPPY, HRD, K10, K11, K12
  * K13, K14, K15, K6, K6L, K7, K8, K9, M4, M5, M6
  * M7, NMI_INT, PRINT_SCREEN, P_O_R, SEEKS_1
  * SLAVE_VECTOR_TABLE, TUTOR, VECTOR_TABLE
  * VIDEO_PARMS
* diskette.asm
  * DISK_INT_1, SEEK, DSKETTE_SETUP, DISKETTE_IO_1
* disk.asm
  * DISK_IO, DISK_SETUP, HD_INT
* keybd.asm
  * K16, KEYBOARD_IO_1, KB_INT_1, SND_DATA
* printer.asm
  * PRINTER_IO_1
* rs232.asm
  * RS232_IO_1
* video.asm
  * ACT_DISP_PAGE, READ_AC_CURRENT, READ_CURSOR, READ_DOT
  * READ_LPEN, SCROLL_DOWN, SCROLL_UP, SET_COLOR, SET_CPOS
  * SET_CTYPE, SET_MODE, WRITE_AC_CURRENT, WRITE_C_CURRENT
  * WRITE_DOT, WRITE_TTY, VIDEO_IO_1, VIDEO_STATE
* bios.asm
  * EQUIPMENT_1, MEMORY_SIZE_DET_1, NMI_INT_1
* bios1.asm
  * CASSETTE_IO_1, GATE_A20, SHUT9
* bios2.asm
  * PRINT_SCREEN_1, RTC_INT, TIME_OF_DAY_1, TIMER_INT_1
* test1.asm
  * C8042, OBF_42, POST1, START_1
* test2.asm
  * C21, POST2, SHUT2, SHUT3, SHUT4, SHUT5, SHUT6, SHUT7
* test3.asm
  * POST3
* test4.asm
  * BEEP, BLINK_INT, CMOS_READ, CMOS_WRITE, CONFIG_BAD, D11
  * DDS, DUMMY_RETURN_1, ERR_BEEP, E_MSG, INT_287, KBD_RESET
  * POST4, PROT_PRT_HEX, PROC_SHUTDOWN, PRT_HEX, PRT_SEG
  * P_MSG, RE_DIRECT, ROM_CHECK, ROM_CHECKSUM, SET_TOD
  * WAITF, XPC_BYTE
* test5.asm
  * POST5, SYSINIT1
* test6.asm
  * BOOT_STRAP_1, POST6, STGTST_CNT, ROM_ERR, XMIT_8042

##2. RAM Address Map##
###2.1 DESG.INC###
####2.1.1 INTERRUPT VECTOR####
| VEC | INT |
|-----|-----|
| 0h    | STG_LOC0      |
| 2h    | NMI_PTR       |
| 5h    | INT5_PTR      |
| 8h    | INT_PTR       |
| 10h   | VIDEO_INT     |
| 13h   | ORG_VECTOR    |
| 18h   | BASIC_PTR     |
| 1Dh   | PARM_PTR      |
| 1Eh   | DISK_POINTER  |
| 1Fh   | EXT_PTR       |
| 40h   | DISK_VECTOR   |
| 41h   | HF_TBL_VEC    |
| 46h   | HF1_TBL_VEC   |
| 70h   | SLAVE_INT_PTR |
| 76h   | HDISK_INT     |
| 400h  | TOS           |
| 500h  | MFG_TEST_RTN  |
| 7C00h | BOOT_LOCN     |

####2.1.2 ROM BIOS DATA####
ADDR=0040:0000 (400H)

#####2.1.2.1 BASIS#####
| ADDR | DATA | STRUCT |
|------|------|--------|
| 400h | RS232_BASE   | DW, DW, DW, DW |
| 408h | PRINTER_BASE | DW, DW, DW, DW |
| 410h | EQUIP_FLAG   | DW             |
| 412h | MFG_TST      | DB             |
| 413h | MEMORY_SIZE  | DW             |
| 415h | MFG_ERR_FLAG | DB, DB         |

#####2.1.2.2 KEYBOARD#####
| ADDR | DATA         | STRUCT         |
|------|--------------|----------------|
| 417h | KB_FLAG      | DB             |
| 418h | KB_FLAG_1    | DB             |
| 419h | ALT_INPUT    | DB             |
| 41Ah | BUFFER_HEAD  | DW             |
| 41Ch | BUFFER_TAIL  | DW             |
| 41Eh | KB_BUFFER    | DW*16          |

#####2.1.2.3 DISKETTE#####
| ADDR | DATA         | STRUCT         |
|------|--------------|----------------|
| 43Eh | SEEK_STATUS  | DB             |
| 43Fh | MOTOR_STATUS | DB             |
| 440h | MOTOR_COUNTD | DB             |
| 441h | DSKETTE_STATUS | DB           |
| 442h | NEC_STATUS   | DB*7           |

#####2.1.2.4 VIDEO#####
| ADDR | DATA         | STRUCT         |
|------|--------------|----------------|
| 449h | CRT_MODE     | DB             |
| 44Ah | CRT_COLS     | DW             |
| 44Ch | CRT_LEN      | DW             |
| 44Eh | CRT_START    | DW             |
| 45Eh | CURSOR_POSN  | DW*8           |
| 46Eh | CURSOR_MODE  | DW             |
| 470h | ACTIVE_PAGE  | DB             |
| 471h | ADDR_6845    | DW             |
| 473h | CRT_MODE_SET | DB             |
| 474h | CRT_PALETTE  | DB             |

#####2.1.2.5 POST and BIOS WORD DATA#####
| ADDR | DATA         | STRUCT         |
|------|--------------|----------------|
| 475h | IO_ROM_INIT  | DW             |
| 477h | IO_ROM_SEG   | DW             |
| 479h | INTR_FLAG    | DW             |

| 4DAh | TIMER_LOW    | DW |
| 4DEh | TIMER_HIGH   | DW |
| 4E0h | TIMER_OFL    | DB |
| 4E2h | BIOS_BREAK   | DB |
| 4E4h | RESET_FLAG   | DW |
| 4E8h | DISK_STATUS1 | DB |
| 4EAh | HF_NUM       | DB |
| 4ECh | CONTROY_BYTE | DB |
| 4EEh | PORT_OFF     | DB |
| 4F0h | PRINT_TIM_OUT | DB, DB, DB, DB |
| 4F8h | RS232_TIM_OUT | DB, DB, DB, DB |


