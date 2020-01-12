Welcome to the myHomeCAN-cci wiki!

### Flash bootloader
While standing in the directory with the bootloader.hex file...
`sudo avrdude -pm64 -cjtag3 -Pusb -Uflash:w:bootloader.hex:a`

### Download application to cci device via can
`sudo python bootloader.py -p /dev/ttyUSB0  -f ../myHomeCAN-cci/Debug/myHomeCan_cci.hex -i 0xFF`

### Flash application
`sudo avrdude -pm64 -cjtag3 -Pusb -U lfuse:w:0xFF:m -U hfuse:w:0x18:m -U efuse:w:0xFF:m && sudo  avrdude -pm64 -cjtag3 -Pusb -Uflash:w:myHomeCan_cci.hex:a`

### Flash application without deleting preflashed bootloader
`sudo  avrdude -D -pm64 -cjtag3 -Pusb -Uflash:w:myHomeCan_cci.hex:a`

### Read flashed application
`sudo  avrdude -pm64 -cjtag3 -Pusb -Uflash:r:flash.hex:i`

### Using python api from mhs with 'Tiny-CAN I-XL' can converter
`sudo python send_receive_sample.py  -b 125`
Output:
`>>>> SENDEN / EMPFANGEN BEISPIEL <<<<`
`Function OpenComplete return successful`
`Driver: DRV_STATUS_CAN_RUN, CAN: CAN_STATUS_OK, Fifo: FIFO_STATUS_OK`
`RX 00040800 EFF     8 00 00 00 00 56 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 55 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 54 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 73 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 74 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 75 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 76 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 77 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 78 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 79 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 7A 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 7B 01 00 00 `
`RX 00040800 EFF     8 00 00 00 00 7C 01 00 00`