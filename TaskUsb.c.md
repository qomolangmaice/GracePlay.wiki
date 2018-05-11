#include "syslib.h"
#include "delay.h"
#include "console.h"
#include "Private.h"
#include "includes.h"
#include "os.h"
#include "os_app_hooks.h"

#include "Rx8025Driver.h"
#include "EepromDriver.h"
#include "SdioDriver.h"
#include "WdtDriver.h"

#include "ff.h"
#include "exfuns.h"
#include "ExFlashDriver.h"
#include "usbh_usr.h" 
#include "Public.h"

#include "TaskMaster.h"

#include "TaskUsb.h"

FirmwareVerioninfoType gFirmwareVerioninfo;

u8 CheckSumByte(u8 *pBuf, u16 size)
{
	u8 chkSum;

	chkSum = 0;
	while(size--)
	{
		chkSum += *pBuf;
		pBuf++;
	}
	return chkSum;
}

u8 ArgCheckFirmwareVersioninfo(void)
{
	EEPROMReadData(FMM_EEPROM_UPGRADE_START,(u8*)&gFirmwareVerioninfo,sizeof(FirmwareVerioninfoType));
	if(gFirmwareVerioninfo.valid == ARG_VALID)
	{
		u8 checksum;

		checksum = CheckSumByte((u8 *)&gFirmwareVerioninfo, sizeof(FirmwareVerioninfoType) - 2);

		if(gFirmwareVerioninfo.check== (u8)(checksum^0xff))
		{
			return TRUE;
		}
	}

	return FALSE;
}
void ArgInitFirmwareVersioninfo(void)
{
	u8 checksum;
	memset((u8 *)&gFirmwareVerioninfo, 0, sizeof(FirmwareVerioninfoType));
	checksum = CheckSumByte((u8 *)&gFirmwareVerioninfo, sizeof(FirmwareVerioninfoType) - 2);
	gFirmwareVerioninfo.check= checksum^0xff;
	gFirmwareVerioninfo.valid = ARG_VALID;
	EEPROMWriteData(FMM_EEPROM_UPGRADE_START,(u8*)&gFirmwareVerioninfo,sizeof(FirmwareVerioninfoType));
}

void SaveFirmwareVersioninfo(void)
{
	u8 checksum;
	checksum = CheckSumByte((u8 *)&gFirmwareVerioninfo, sizeof(FirmwareVerioninfoType) - 2);
	gFirmwareVerioninfo.check= checksum^0xff;
	gFirmwareVerioninfo.valid = ARG_VALID;
	EEPROMWriteData(FMM_EEPROM_UPGRADE_START,(u8*)&gFirmwareVerioninfo,sizeof(FirmwareVerioninfoType));
}

//用户测试主程序
//返回值:0,正常
//       1,有问题
u8 USBMassStorageDiskCheck(void)
{ 
	u8 res=0;
	u32 total,free;
	f_mount(fs[2],"2:",1);	//挂载SD卡 
	res=exf_getfree("2:",&total,&free);
	if(res==0)
	{
		TASKFS_DBGMSG("FATFS OK!\r\n\r\n");  
		TASKFS_DBGMSG("U Disk(2) Total Size:%d MB\r\n\r\n",(total>>10)); 
		TASKFS_DBGMSG("U Disk(2)  Free Size:%d MB\r\n\r\n",(free>>10)); 
	}
	return res;
} 

#if SD_CARD_DISK>0
u8 SDIODiskCheck(void)
{ 
	u8 res=0;
	u32 total,free;
	f_mount(fs[0],"0:",1);	//挂载SD卡 
	res=exf_getfree("0:",&total,&free);
	if(res==0)
	{
		TASKFS_DBGMSG("TF CARD(0) Total Size:%d MB\r\n\r\n",(total>>10)); 
		TASKFS_DBGMSG("TF CARD(0)  Free Size:%d MB\r\n\r\n",(free>>10)); 
	}
	else
	{
		TASKFS_DBGMSG("please plus TF CARD\r\n\r\n"); 
	}
	return res;
} 
#endif
#if SPI_FLASH_DISK>0
u8 SPIFLASHDiskCheck(void)
{ 
	u8 res=0;
	u32 total,free;
	f_mount(fs[1],"1:",1); 	//挂载FLASH
	res=exf_getfree("1:",&total,&free);
	if(res==0)
	{  
		TASKFS_DBGMSG("FLASH(1) Total Size:%d MB\r\n\r\n",(total>>10)); 
		TASKFS_DBGMSG("FLASH(1) Free Size:%d MB\r\n\r\n",(free>>10)); 
	}
	else
	{
		TASKFS_DBGMSG("please check spi flash\r\n\r\n");
	}
	return res;
} 
#endif

void USBDiskCheck(void)
{
	u8 res=0;
	u32 total,free;
	f_mount(fs[2],"2:",1); 	//挂载U盘
	res=exf_getfree("2:",&total,&free);
	if(res==0)
	{
		SetUSBMassStorageState(USH_USR_FS_READY);
		TASKFS_DBGMSG("FATFS OK!\r\n\r\n");  
		TASKFS_DBGMSG("U Disk Total Size:%d MB\r\n\r\n",(total>>10)); 
		TASKFS_DBGMSG("U Disk  Free Size:%d MB\r\n\r\n",(free>>10)); 
	} 
	else
	{
		TASKFS_DBGMSG("FATFS fail!\r\n\r\n"); 
		SetUSBMassStorageState(USH_USR_FS_INIT);
	}
}
u8 GetScriptFileFromUSBDisk(FirmwareVerioninfoType *firmwareVerioninfo)
{
	u8 ret=0;
	u32 len;
	FIL scriptFile;
	f_mount(fs[2],"2:",1);
	
	ret = f_open(&scriptFile, (TCHAR*)"2:\\hwscript.txt", FA_OPEN_EXISTING | FA_READ);
	if(ret)
	{
		SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
		TASKFS_DBGMSG("scriptFile not exist\n\r");
	}
	else if(scriptFile.fsize<FMC_FLASH_PAGE_SIZE&&scriptFile.fsize>0)
	{
		char *start=NULL;
		char *end=NULL;
		u8 *packetBuff = safe_malloc(FMC_FLASH_PAGE_SIZE);
		memset((u8*)firmwareVerioninfo,0,sizeof(FirmwareVerioninfoType));
		memset(packetBuff,0,FMC_FLASH_PAGE_SIZE);
		ret = f_read(&scriptFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);//Read data from file. 
		if(ret==0)
		{
			
			TASKFS_DBGMSG("%s",packetBuff);
			start = (char*)packetBuff;
			while(1)
			{
				if(memcmp(start,"user:",4)==0)
				{
					start += 4;
					end = strstr((const char*)start,"psw:");
					
					if(end)
					{
						len = end-start;
						if(len>0&&len<=USER_LEN)
						{
							memcpy(firmwareVerioninfo->admin,start,len);
						}
						else
						{
							TASKFS_DBGMSG("user error\n\r");
							break;
						}
					}
					else
					{
						TASKFS_DBGMSG("psw not exist\n\r");
						break;
					}
					
					start =end + 4;
				}
				else
				{
					TASKFS_DBGMSG("user not exist\n\r");
					break;
				}
				end = strstr(start,"validity duration:20");
				if(end)
				{
					len = end-start;
					if(len>0&&len<=PW_LEN)
					{
						memcpy(firmwareVerioninfo->pass,start,len);
					}
					else
					{
						TASKFS_DBGMSG("psw error\n\r");
						break;
					}
					start = end+20;
				}
				else
				{
					Trace("psw not exist\n\r");
					break;
				}
				end = strstr(start,"action:");
				if(end)
				{
					len = end-start;
					if(len<OPERATION_TIME)
					{
						firmwareVerioninfo->USBDiskUpgrade.dateTime.year =  ((*(start)-'0')<<4)|(*(start+1)-'0');
						firmwareVerioninfo->USBDiskUpgrade.dateTime.month=  ((*(start+3)-'0')<<4)|(*(start+4)-'0');
						firmwareVerioninfo->USBDiskUpgrade.dateTime.day =  ((*(start+6)-'0')<<4)|(*(start+7)-'0');
						firmwareVerioninfo->USBDiskUpgrade.dateTime.hour=  ((*(start+9)-'0')<<4)|(*(start+10)-'0');
						firmwareVerioninfo->USBDiskUpgrade.dateTime.minute=  ((*(start+12)-'0')<<4)|(*(start+13)-'0');
						firmwareVerioninfo->USBDiskUpgrade.dateTime.second=  ((*(start+15)-'0')<<4)|(*(start+16)-'0');
					}
					else
					{
						TASKFS_DBGMSG("datetime error\n\r");
						break;
					}
					start = end+7;
				}
				else
				{
					TASKFS_DBGMSG("datetime not exist\n\r");
					break;
				}
				if(memcmp(start,"upgrade",7)==0)
				{
					firmwareVerioninfo->actionType = ACTION_UPGRADE;
				}
				else if(memcmp(start,"export log",10)==0)
				{
					//test exportlog file run.bin in SPIDisk
					firmwareVerioninfo->actionType = ACTION_EXPORTLOG;
				}
				else if(memcmp(start,"export param",10)==0)
				{
					//test export para file hwscript.txt in SPIDisk
					firmwareVerioninfo->actionType = ACTION_EXPORTPARAM;
				}
				else if(memcmp(start,"import param",10)==0)
				{
					//test import para file hwscript.txt in SPIDisk
					firmwareVerioninfo->actionType = ACTION_IMPORTPARAM;
				}
				break;
			}
			
			switch(firmwareVerioninfo->actionType)
			{
				case ACTION_UPGRADE:
					SetUSBMassStorageState(USH_USR_FS_UPGRADE);
					break;
				case ACTION_EXPORTLOG:
					SetUSBMassStorageState(USH_USR_FS_EXPORTLOG);
					break;
				case ACTION_IMPORTPARAM:
					SetUSBMassStorageState(USH_USR_FS_IMPORTPARAM);
					break;
				case ACTION_EXPORTPARAM:
					SetUSBMassStorageState(USH_USR_FS_EXPORTPARAM);
					break;
				default:
					SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
					break;
			}
			
		}
		safe_free(packetBuff);
			
	}
	else
	{
		SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
		TASKFS_DBGMSG("scriptFile size error\n\r");
	}
	
	f_close(&scriptFile);
	return firmwareVerioninfo->actionType;
}
void UDiskSPIDiskBetweenCopyFile(u8 action)
{
	
	u8 ret=0;
	u32 len;
	FIL SpiFile;
	FIL USBFile;
	u32 filePostion=0;
	u8 *packetBuff = safe_malloc(FMC_FLASH_PAGE_SIZE);
	switch(action)
	{
		case ACTION_UPGRADE:
		{
			
//			u16 cacucrc,crc;
//			u8 appexistcode=0;
//			if(lastFirmwareVerioninfo->runDisk.fileSize<APP_CODE_BIN_MIN_SIZE||lastFirmwareVerioninfo->runDisk.fileSize>APP_CODE_BIN_MAX_SIZE||IsBuffFill(lastFirmwareVerioninfo->runDisk.codeBinV,FIRMWARE_VERSION_SIZE)==TRUE)
//			{
//				//版本参数区APP的版本为全ARG_FILL_CH
//				//APP 中没有程序，第一次写程序
//				appexistcode = 0;
//				
//			}
//			else
//			{
//				
//				//APP 中已有程序，更新程序程序
//				memset(packetBuff,0,FMC_FLASH_PAGE_SIZE);
//			
//				//1 Get RUN firmware version
//			    *((u32*)&packetBuff[0])=*(u32*)(FMC_IAP_PROGARM_ADDR+APP_VERSION_ADDR);
//				*((u32*)&packetBuff[4])=*(u32*)(FMC_IAP_PROGARM_ADDR+APP_VERSION_ADDR+4);
//				*((u32*)&packetBuff[8])=*(u32*)(FMC_IAP_PROGARM_ADDR+APP_VERSION_ADDR+8);
//				packetBuff[10]=0;
//				memcpy(curFirmwareVerioninfo->runDisk.codeBinV,packetBuff,FIRMWARE_VERSION_SIZE);

//				if(IsBuffFill(curFirmwareVerioninfo->runDisk.codeBinV,FIRMWARE_VERSION_SIZE)==TRUE)
//				{
//					//APP 中有程序，但版本不正确
//					appexistcode = 0;
//				}
//				else
//				{	
//					//APP 中有程序
//					appexistcode = 1;
//				}
//				
//			}
//			
//			while(1)
//			{
//					//2 Get USBDisk firmware version
//					f_mount(fs[2],"2:",1);
//					ret = f_open(&USBFile, (TCHAR*)"2:\\upgrade.bin", FA_OPEN_EXISTING | FA_READ);
//					if(ret)
//					{
//							memset(curFirmwareVerioninfo->USBDiskUpgrade.codeBinV,0,FIRMWARE_VERSION_SIZE);
//							TASKFS_DBGMSG("usb disk upgrade.bin not exist\n\r");
//							break;
//					}
//					cacucrc = 0;
//					for(filePostion=0;filePostion<USBFile.fsize;filePostion+=len)
//					{
//					
//							f_read(&USBFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);

//							if((len<FMC_FLASH_PAGE_SIZE)||(filePostion+FMC_FLASH_PAGE_SIZE==USBFile.fsize))
//							{
//								cacucrc = GetCRCTT(packetBuff, len-2, cacucrc);
//								crc = *((u16*)&packetBuff[len-2]);
//							}
//							else
//								cacucrc = GetCRCTT(packetBuff, len, cacucrc);
//					}
//					if(cacucrc==crc)
//					{
//						TASKFS_DBGMSG("\n\rusb disk upgrade.bin crc check ok\n\r");
//						
//					}
//					else
//					{
//						TASKFS_DBGMSG("\n\rusb disk upgrade.bin crc fail cacucrc:%04x,crc:%04x\n\r",cacucrc,crc);
//						break;
//						
//					}
//					f_lseek(&USBFile,APP_VERSION_ADDR);
//					ret = f_read(&USBFile, curFirmwareVerioninfo->USBDiskUpgrade.codeBinV, FIRMWARE_VERSION_SIZE, &len);//Read data from file. 
//					if(ret)
//					{
//							memset(curFirmwareVerioninfo->USBDiskUpgrade.codeBinV,0,FIRMWARE_VERSION_SIZE);
//							TASKFS_DBGMSG("usb disk upgrade.bin error\n\r");
//							break;
//					}
//					curFirmwareVerioninfo->USBDiskUpgrade.fileSize = USBFile.fsize;
//					//USBDisk firmware version != RUN firmware version  
//					if(memcmp(curFirmwareVerioninfo->USBDiskUpgrade.codeBinV,curFirmwareVerioninfo->runDisk.codeBinV,FIRMWARE_VERSION_SIZE))
//					{
//							f_mount(fs[1],"1:",1);
//							
//							if(appexistcode==0||memcmp(curFirmwareVerioninfo->runDisk.codeBinV,lastFirmwareVerioninfo->SpiDisk.codeBinV,FIRMWARE_VERSION_SIZE))
//							{
//								//上次是备份到lastrun.bin或还没有备份过
//								ret = f_open(&SpiFile, (TCHAR*)"1:\\run.bin", FA_CREATE_ALWAYS | FA_READ|FA_WRITE);
//							}
//							else
//							{
//								//上次是备份到run.bin
//								ret = f_open(&SpiFile, (TCHAR*)"1:\\lastrun.bin", FA_CREATE_ALWAYS | FA_READ|FA_WRITE);
//							}
//							
//							if(ret)
//							{
//									TASKFS_DBGMSG("create spi run.bin fail\n\r");
//									break;
//							}
//							f_lseek(&USBFile,0);
//							//write file to spidisk,rundisk
//							for(filePostion=0;filePostion<USBFile.fsize;filePostion+=len)
//							{
//									f_read(&USBFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);
//									f_write(&SpiFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);
//									WriteUpgradeFileToMCU(packetBuff,len,filePostion);
//									
//							}
//							
//							if(appexistcode==0||memcmp(curFirmwareVerioninfo->runDisk.codeBinV,lastFirmwareVerioninfo->SpiDisk.codeBinV,FIRMWARE_VERSION_SIZE))
//							{
//								//上次是备份到lastrun.bin或还没有备份过
//								curFirmwareVerioninfo->SpiDisk.dateTime = Rx8025GetTime();
//								memcpy(curFirmwareVerioninfo->SpiDisk.codeBinV,curFirmwareVerioninfo->USBDiskUpgrade.codeBinV,FIRMWARE_VERSION_SIZE);
//								curFirmwareVerioninfo->SpiDisk.fileSize = curFirmwareVerioninfo->USBDiskUpgrade.fileSize;
//								//
//								curFirmwareVerioninfo->SpiDiskLastFile.dateTime = lastFirmwareVerioninfo->SpiDiskLastFile.dateTime;
//								memcpy(curFirmwareVerioninfo->SpiDiskLastFile.codeBinV,lastFirmwareVerioninfo->SpiDiskLastFile.codeBinV,FIRMWARE_VERSION_SIZE);
//								curFirmwareVerioninfo->SpiDiskLastFile.fileSize = lastFirmwareVerioninfo->SpiDiskLastFile.fileSize;

//							}
//							else
//							{
//								//上次是备份到run.bin
//								curFirmwareVerioninfo->SpiDiskLastFile.dateTime = Rx8025GetTime();
//								memcpy(curFirmwareVerioninfo->SpiDiskLastFile.codeBinV,curFirmwareVerioninfo->USBDiskUpgrade.codeBinV,FIRMWARE_VERSION_SIZE);
//								curFirmwareVerioninfo->SpiDiskLastFile.fileSize = curFirmwareVerioninfo->USBDiskUpgrade.fileSize;
//								//
//								curFirmwareVerioninfo->SpiDiskLastFile.dateTime = lastFirmwareVerioninfo->SpiDiskLastFile.dateTime;
//								memcpy(curFirmwareVerioninfo->SpiDiskLastFile.codeBinV,lastFirmwareVerioninfo->SpiDiskLastFile.codeBinV,FIRMWARE_VERSION_SIZE);
//								curFirmwareVerioninfo->SpiDiskLastFile.fileSize = lastFirmwareVerioninfo->SpiDiskLastFile.fileSize;
//							}
//							curFirmwareVerioninfo->runDisk.dateTime = Rx8025GetTime();
//							memcpy(curFirmwareVerioninfo->runDisk.codeBinV,curFirmwareVerioninfo->USBDiskUpgrade.codeBinV,FIRMWARE_VERSION_SIZE);
//							curFirmwareVerioninfo->runDisk.fileSize = curFirmwareVerioninfo->USBDiskUpgrade.fileSize;
//							f_close(&SpiFile);
//							memcpy((u8*)lastFirmwareVerioninfo,(u8*)curFirmwareVerioninfo,sizeof(FirmwareVerioninfoType));
//							SaveFirmwareVersioninfo();
//							TASKFS_DBGMSG("\n\rUSBDisk upgrade.bin write to runDisk\n\r");
//							TASKFS_DBGMSG("\n\rUSBDisk upgrade.bin write to SpiDisk\n\r");
//							
//					}
//					else
//					{
//							
//							TASKFS_DBGMSG("USBDisk firmware version == RUN firmware version branch APP\n\r");
//							
//					}
//			
//					SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
//					break;
//			}
//			
//			f_close(&USBFile);
		}
		break;
	case ACTION_EXPORTLOG:
		{
			while(1)
			{
				//open SPIDisk import file
				f_mount(fs[1],"1:",1);
				ret = f_open(&SpiFile, (TCHAR*)"1:\\hwpara.txt", FA_OPEN_EXISTING | FA_READ);
				if(ret)
				{
						TASKFS_DBGMSG("spi disk hwpara.txt not exist\n\r");
						break;
				}

				//copy USBDisk import file to SpiDisk
				f_mount(fs[2],"2:",1);
				//上次是备份到lastrun.bin或还没有备份过
				ret = f_open(&USBFile, (TCHAR*)"2:\\hwlog.txt", FA_CREATE_ALWAYS | FA_WRITE);
				
				if(ret)
				{
						TASKFS_DBGMSG("create hwlog.txt fail\n\r");
						break;
				}
				//f_lseek(&SpiFile,0);
				//write file to spidisk,rundisk
				for(filePostion=0;filePostion<SpiFile.fsize;filePostion+=len)
				{
						f_read(&SpiFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);
						f_write(&USBFile, packetBuff, len, &len);
						
				}
				f_close(&USBFile);
				TASKFS_DBGMSG("copy SPIDisk export file to UUSBDisk succes\n\r");

				SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
				break;
			}
			f_close(&SpiFile);
		}
		break;
	case ACTION_EXPORTPARAM:
		{
			while(1)
			{
				//open SPIDisk import file
				f_mount(fs[1],"1:",1);
				ret = f_open(&SpiFile, (TCHAR*)"1:\\hwpara.txt", FA_OPEN_EXISTING | FA_READ);
				if(ret)
				{
						TASKFS_DBGMSG("spi disk hwpara.txt not exist\n\r");
						break;
				}

				//copy USBDisk import file to SpiDisk
				f_mount(fs[2],"2:",1);
				//上次是备份到lastrun.bin或还没有备份过
				ret = f_open(&USBFile, (TCHAR*)"2:\\hwparamout.txt", FA_CREATE_ALWAYS |FA_WRITE);
				
				if(ret)
				{
						TASKFS_DBGMSG("create hwparamout.txt fail\n\r");
						break;
				}
				//f_lseek(&SpiFile,0);
				//write file to spidisk,rundisk
				for(filePostion=0;filePostion<SpiFile.fsize;filePostion+=len)
				{
						f_read(&SpiFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);
						f_write(&USBFile, packetBuff, len, &len);
						
				}
				f_close(&USBFile);
				TASKFS_DBGMSG("copy SPIDisk export file to UUSBDisk succes\n\r");

				SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
				break;
			}
			f_close(&SpiFile);
		}
		break;
	case ACTION_IMPORTPARAM:
		{
			while(1)
			{
				//open USBDisk import file
				f_mount(fs[2],"2:",1);
				ret = f_open(&USBFile, (TCHAR*)"2:\\hwpara.txt", FA_OPEN_EXISTING | FA_READ);
				if(ret)
				{
						TASKFS_DBGMSG("usb disk hwpara.txt not exist\n\r");
						break;
				}

				//copy USBDisk import file to SpiDisk
				f_mount(fs[1],"1:",1);
				//上次是备份到lastrun.bin或还没有备份过
				ret = f_open(&SpiFile, (TCHAR*)"1:\\hwpara.txt", FA_CREATE_ALWAYS | FA_WRITE);
				
				if(ret)
				{
						TASKFS_DBGMSG("create hwpara.txt fail in SpiDisk\n\r");
						break;
				}
				//f_lseek(&USBFile,0);
				//write file to spidisk,rundisk
				for(filePostion=0;filePostion<USBFile.fsize;filePostion+=len)
				{
						f_read(&USBFile, packetBuff, FMC_FLASH_PAGE_SIZE, &len);
						f_write(&SpiFile, packetBuff, len, &len);
						
				}
				f_close(&SpiFile);
				TASKFS_DBGMSG("copy USBDisk import file to SpiDisk succes\n\r");

				SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
				break;
			}
			f_close(&USBFile);
		}
		break;
	default:
		SetUSBMassStorageState(USH_USR_FS_CHECK_APPCRC);
		break;
	}
	safe_free(packetBuff);
}

void TaskUsb(void *pdata)
{

	u8 USBMassStorageState;
	u8 action;
	while(TaskAllStartCodeFlag != TASK_ALLSTART_RUN)
	{
		API_OSTimeDly(OS_TICKS_PER_SEC);
	}
	
	exfuns_init();			//为fatfs文件系统分配内存

#if SD_CARD_DISK>0
 	SDIODiskCheck();
#endif
	
#if SPI_FLASH_DISK>0
 	SPIFLASHDiskCheck();
#endif
	
	SetUSBMassStorageState(USH_USR_FS_INIT);
	//初始化USB主机
  	USBH_Init(&USB_OTG_Core,USB_OTG_FS_CORE_ID,&USB_Host,&USBH_MSC_cb,&USR_Callbacks);  
	Trace("TaskUsb...\n");
	while(1)
	{
		//DEBUG_TRACE;
		USBH_Process(&USB_OTG_Core, &USB_Host);
		API_OSTimeDly(OS_TICKS_PER_SEC/1000);
		if(USBH_UDISK_Status())
		{
			USBMassStorageState = GetUSBMassStorageState();
			switch(USBMassStorageState)
			{
				case USH_USR_FS_INIT:
					break;
				case USH_USR_FS_GET:
					USBDiskCheck();
					break;
				case USH_USR_FS_READY:
					{
						FirmwareVerioninfoType *firmwareVerioninfo=safe_malloc(sizeof(FirmwareVerioninfoType));
						action=GetScriptFileFromUSBDisk(firmwareVerioninfo);
						safe_free(firmwareVerioninfo);
						API_OSTimeDly(OS_TICKS_PER_SEC);
					}
					break;
				case USH_USR_FS_UPGRADE:
					//USB_OTG_BSP_DisableInterrupt();
					IWDG_Init(4,500); //与分频数为64,重载值为500,溢出时间为1s	
					while(1);
//					gFeeDogFlag = 0;
					while(1);
				case USH_USR_FS_EXPORTLOG:
				case USH_USR_FS_EXPORTPARAM:
				case USH_USR_FS_IMPORTPARAM:
					UDiskSPIDiskBetweenCopyFile(action);
					API_OSTimeDly(OS_TICKS_PER_SEC);
					break;
				case USH_USR_FS_CHECK_APPCRC:
					//CodeCheckAPPCRC(&gFirmwareVerioninfo);
					API_OSTimeDly(OS_TICKS_PER_SEC);
					break;
				case USH_USR_FS_BRANCH_APP:
					//BranchTo(FMC_IAP_PROGARM_ADDR);
					break;
				default:
					SetUSBMassStorageState(USH_USR_FS_INIT);
					break;
				
			}
		}
		else
		{
			API_OSTimeDly(OS_TICKS_PER_SEC);
			
//			USBMassStorageState = GetUSBMassStorageState();
//			if(USBMassStorageState==USH_USR_FS_BRANCH_APP)
//				BranchTo(FMC_IAP_PROGARM_ADDR);
//			else
//				CodeCheckAPPCRC(&gFirmwareVerioninfo);
		}

	}
}

