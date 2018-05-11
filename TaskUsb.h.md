#ifndef __TASKUSB_H__
#define __TASKUSB_H__

void TaskUsb(void *pdata);
#define ARG_VALID  0x5A


#define FMM_EEPROM_UPGRADE_START  0
#define FMM_EEPROM_UPGRADE_SIZE   128

#define FMC_FLASH_PAGE_SIZE   2048

#define ACTION_UPGRADE      0xA1
#define ACTION_EXPORTLOG    0xA2
#define ACTION_EXPORTPARAM  0xA3
#define ACTION_IMPORTPARAM  0xA4
#define ACTION_BRANCH_APP   0xA5

extern u8 ArgCheckFirmwareVersioninfo(void);

extern void ArgInitFirmwareVersioninfo(void);


#endif

