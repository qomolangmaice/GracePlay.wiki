#include "config.h"
#include "string.h"
#include "RtcDriver.h"
#include "Rx8025Driver.h"
//u8 gFeeDogFlag=1;
static u8 PowerDownFlag=(1<<5);
const DateTimeType MinDateTime = {
	18, 1, 1, 0, 0, 0
};

const DateTimeType MaxDateTime = {
	99, 12, 31, 23, 59, 59
};
//如要检测掉电情况，要先读一次时间
#if RX8025 > 0
static OS_SEM RX8025Sem;
#define I2C_PORT_RX8025 I2C1
#define I2C_TIMEOUT_MAX 1000
#define RX8025_DELAY_HZ   10
static u32 gRtcSecond = 0;
u8 Rx8025THWInit(void)
{
	OS_ERR err;
	GPIO_InitTypeDef GPIO_InitStructure;
	I2C_InitTypeDef I2C_InitStructure; 
	static u8 first=0;
//	gFeeDogFlag = 1;
	if(first==0)
	{
		OSSemCreate(&RX8025Sem,(CPU_CHAR*)"RX8025",1,&err);
		if (err != OS_ERR_NONE){return FALSE;}
		first = 1;
	}
	
	RCC_APB1PeriphClockCmd(RCC_APB1Periph_I2C1, ENABLE); 
	RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_GPIOB, ENABLE); 
	/* Configure I2C1 pins: SCL and SDA */  
	GPIO_InitStructure.GPIO_Pin = GPIO_Pin_8 | GPIO_Pin_9; 
	GPIO_InitStructure.GPIO_Speed = GPIO_Speed_100MHz; 
	GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF; 
	GPIO_InitStructure.GPIO_OType = GPIO_OType_OD; 
	GPIO_Init(GPIOB, &GPIO_InitStructure); 
	/* The I2C1_SCL and I2C1_SDA pins are now connected to their AF 
	* so that the USART1 can take over control of the 
	* pins 
	*/  
	GPIO_PinAFConfig(GPIOB, GPIO_PinSource8, GPIO_AF_I2C1); // 
	GPIO_PinAFConfig(GPIOB, GPIO_PinSource9, GPIO_AF_I2C1); 
	/* Configure I2C1 */ 
	/* I2C DeInit */ 
	I2C_DeInit(I2C_PORT_RX8025); 
	/* Enable the I2C peripheral */ 
	I2C_Cmd(I2C_PORT_RX8025, ENABLE); 
	/* I2C configuration */  
	I2C_InitStructure.I2C_Mode = I2C_Mode_I2C;  
	I2C_InitStructure.I2C_DutyCycle = I2C_DutyCycle_2;  
	I2C_InitStructure.I2C_OwnAddress1 = 0x64; 
	I2C_InitStructure.I2C_Ack = I2C_Ack_Enable;  
	I2C_InitStructure.I2C_AcknowledgedAddress = I2C_AcknowledgedAddress_7bit; 
	I2C_InitStructure.I2C_ClockSpeed = 10000;  
	I2C_Init(I2C_PORT_RX8025, &I2C_InitStructure); 
	return TRUE;
}
u8 RX8025Write(u8 eEp, u8 *src, u8 len)
{

	OS_ERR err;
    u8 ret=0xff;
	u16 i=0;
	u32 timeout = I2C_TIMEOUT_MAX; 
	
	if(len==0){return ret;}
    OSSemPend(&RX8025Sem,0,OS_OPT_PEND_BLOCKING,0,&err); 
	
	/* Generate the Start Condition */ 
	I2C_GenerateSTART(I2C_PORT_RX8025, ENABLE); 
	/* Test on I2C1 EV5, Start trnsmitted successfully and clear it */ 
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */ 
	while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_MODE_SELECT)) 
	{ /* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_WRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 
	/* Send Memory device slave Address for write */ 
	I2C_Send7bitAddress(I2C_PORT_RX8025, eEp, I2C_Direction_Transmitter); 
	/* Test on I2C1 EV6 and clear it */ 
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */ 
	while(!I2C_CheckEvent(I2C_PORT_RX8025,  I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED)) 
	{ 
	/* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_WRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 

	/* Send I2C1 location address LSB */ 
	I2C_SendData(I2C_PORT_RX8025, src[0]); 
	/* Test on I2C1 EV8 and clear it */ 
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */ 
	while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_BYTE_TRANSMITTED)) 
	{ /* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_WRET;  
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 
	/* Send Data */ 
	for(i=1;i<len;i++)
	{
		
		I2C_SendData(I2C_PORT_RX8025, src[i]); 
		/* Test on I2C1 EV8 and clear it */ 
		timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */ 
		while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_BYTE_TRANSMITTED)) 
		{ 
		/* If the timeout delay is exeeded, exit with error code */ 
			if ((timeout--) == 0) 
				goto RX8025_WRET; 
			API_OSTimeDly(RX8025_DELAY_HZ);
		} 
	}
	ret = 0;
RX8025_WRET:
	/* Send I2C1 STOP Condition */ 
	I2C_GenerateSTOP(I2C_PORT_RX8025, ENABLE); 
	if(ret==0xff)
	Rx8025THWInit();
	API_OSTimeDly(RX8025_DELAY_HZ);
	
	OSSemPost (&RX8025Sem,OS_OPT_POST_1,&err);	
	/* If operation is OK, return 0 */ 
	return ret; 	
}

u8 RX8025Read(u8 eEp, u8 *dst,  u8 *Eaddr, u8 EaddrNByte,u8 len)
{

	OS_ERR err;
    u8 ret=0xff;
	u16 i=0;
	u32 timeout = I2C_TIMEOUT_MAX; 
	if(len==0){return ret;}
    OSSemPend(&RX8025Sem,0,OS_OPT_PEND_BLOCKING,0,&err); 
	
	/* Generate the Start Condition */  
	I2C_GenerateSTART(I2C_PORT_RX8025, ENABLE); 
	/* Test on I2C1 EV5 and clear it */  
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */  

	DEBUG_TRACE;
	
	while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_MODE_SELECT)) 
	{  
	/* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_RRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 

	DEBUG_TRACE;
	
	/* Send DCMI selcted device slave Address for write */  
	I2C_Send7bitAddress(I2C_PORT_RX8025, eEp, I2C_Direction_Transmitter);  
	/* Test on I2C1 EV6 and clear it */  
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */ 
	while(!I2C_CheckEvent(I2C_PORT_RX8025,  I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED)) 
	{  
	/* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_RRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 

	DEBUG_TRACE;
	
	/* Send I2C1 location address LSB */ 
	I2C_SendData(I2C_PORT_RX8025, Eaddr[0]); 
	/* Test on I2C1 EV8 and clear it */  
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */  
	while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_BYTE_TRANSMITTED)) 
	{  
	/* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_RRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 

	DEBUG_TRACE;
	
	API_OSTimeDly(RX8025_DELAY_HZ);
	/* Clear AF flag if arised */  
	//I2C1->SR1 |= (uint16_t)0x0400; 
	/* Generate the Start Condition */  
	I2C_GenerateSTART(I2C_PORT_RX8025, ENABLE); 
	/* Test on I2C1 EV6 and clear it */  
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */  
	while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_MODE_SELECT)) 
	{  
	/* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_RRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 
	/* Send DCMI selcted device slave Address for write */  
	I2C_Send7bitAddress(I2C_PORT_RX8025, eEp, I2C_Direction_Receiver); /* Test on I2C1 EV6 and clear it */  
	timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */  
	while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED)) 
	{  
	/* If the timeout delay is exeeded, exit with error code */ 
		if ((timeout--) == 0) 
			goto RX8025_RRET; 
		API_OSTimeDly(RX8025_DELAY_HZ);
	} 
	for(i=0;i<len;i++)
	{
		if(i+1==len)
		{
			/* Prepare an NACK for the next data received */ 
			I2C_AcknowledgeConfig(I2C_PORT_RX8025, DISABLE); 
		}
		else
		{
			I2C_AcknowledgeConfig(I2C_PORT_RX8025, ENABLE); 
		}
		/* Test on I2C1 EV7 and clear it */  
		timeout = I2C_TIMEOUT_MAX; /* Initialize timeout value */  
		while(!I2C_CheckEvent(I2C_PORT_RX8025, I2C_EVENT_MASTER_BYTE_RECEIVED)) 
		{  
		/* If the timeout delay is exeeded, exit with error code */ 
		//while(1);  
			if ((timeout--) == 0) 
				goto RX8025_RRET; 
			API_OSTimeDly(RX8025_DELAY_HZ);
		}
		
		/* Receive the Data */  
		dst[i] = I2C_ReceiveData(I2C_PORT_RX8025);
	}
	/* Prepare Stop after receiving data */ 
	
	ret = len;
	
RX8025_RRET:
	I2C_GenerateSTOP(I2C_PORT_RX8025, ENABLE); 
	if(ret==0xff)
	Rx8025THWInit();
	OSSemPost (&RX8025Sem,OS_OPT_POST_1,&err);	
	return ret; 

}
void Rx8025Init(void)
{
	u8 data[2];

	Rx8025GetTime();

	data[0]=0x0E;
	data[1]=(0x1<<6) | 0x03;						//24小时制,1Hz输出
	RX8025Write(0x64,data,1);
	//OSTimeDly(1);
	API_OSTimeDly(OS_TICKS_PER_SEC/1000);
 	data[0]=0x0F;
	data[1]=(1<<5);									//2.1V检测电压,电压检测,停振检测,掉电检测
	RX8025Write(0x64,data,1);
}

u8 Rx8025SetTime(DateTimeType dt)
{
	u8 data[8];
	u32 calibrateTimeSecond = DataTimeToSecond(dt);
	RtcSetTime(calibrateTimeSecond);
	data[1]=Byte2Bcd(dt.second & 0x7F);
	data[2]=Byte2Bcd(dt.minute & 0x7F);
	data[3]=Byte2Bcd(dt.hour & 0x3F);
	data[4]=0x00;
	data[5]=Byte2Bcd(dt.day & 0x3F);
	data[6]=Byte2Bcd(dt.month & 0x1F);
	data[7]=Byte2Bcd(dt.year);

	data[0]=0x00;
	TraceHex(data,8);
	if(RX8025Write(0x64,data,8) > 0)
	{
		Trace("True\n\r");
		return TRUE;
	}
	Trace("False\n\r");
	return FALSE;
}

//读取8025时间
//会进行电压检测,停振检测,掉电检测
DateTimeType Rx8025GetTime(void)
{
	u8 ret[16];
	u8 eaddr;
	DateTimeType dt;

	eaddr = 0;
	memset(ret, 0, 16);
	if(RX8025Read(0x64, ret, &eaddr, 1, 16) == 16)
	{
		PowerDownFlag=(ret[0x0F] & 0x70);			//低压,停振，上电检测结果
	}

	dt.second=Bcd2Byte(ret[0] & 0x7F);
	dt.minute=Bcd2Byte(ret[1] & 0x7F);
	dt.hour=Bcd2Byte(ret[2] & 0x3F);
	dt.day=Bcd2Byte(ret[4] & 0x3F);
	dt.month=Bcd2Byte(ret[5] & 0x1F);
	dt.year=Bcd2Byte(ret[6]);
//	TraceHex(ret,16);
	return dt;
}
DateTimeType Rx8025GetBCDTime(void)
{
	
	DateTimeType dt;
#if 0
	u8 ret[16];
	u8 eaddr;
	eaddr = 0;
	memset(ret, 0, 16);

	if(RX8025Read(0x64, ret, &eaddr, 1, 16) == 16)
	{
		//PowerDownFlag=(ret[0x0F] & 0x70);			//低压,停振，上电检测结果
	}

	dt.second=Bcd2Byte(ret[0] & 0x7F);
	dt.minute=Bcd2Byte(ret[1] & 0x7F);
	dt.hour=Bcd2Byte(ret[2] & 0x3F);
	dt.day=Bcd2Byte(ret[4] & 0x3F);
	dt.month=Bcd2Byte(ret[5] & 0x1F);
	dt.year=Bcd2Byte(ret[6]);
#else
	u32 second;
	second = RtcGetTime();
	dt = SecondToDataTime(second);
#endif
//	TraceHex(ret,16);
	return dt;
}
//取得掉电低电停振检测标志
u8 GetPowerFlag(void)
{
	return PowerDownFlag;
}
//复位标志
void ResetPowerFlag(void)
{
	Rx8025Init();
	PowerDownFlag=(1<<5);
}
#if 0

//喂独立看门狗
void IWDG_Feed(void)
{
	IWDG_ReloadCounter();//reload
}
#endif
void RtcAddSecond(u8 arg)
{
	CPU_SR_ALLOC();
	OS_CRITICAL_ENTER();//进入临界区
	gRtcSecond++;
	OS_CRITICAL_EXIT();	//退出临界区
//	if(gFeeDogFlag)
//		IWDG_Feed();
}

void CalibrateTimeBy8025(void)
{
	u32 second = 0;
	u8 *p = safe_malloc(sizeof(DateTimeType));
	DateTimeType *pDatetime = (DateTimeType *)p;

	*pDatetime = Rx8025GetTime();
	second = DataTimeToSecond(*pDatetime);
	if(IsDateTimeValid(pDatetime) == TRUE)
	{
		RtcSetTime(second);
	}

	safe_free(p);
}


#endif
void RtcSetTime(u32 time)
{
#if RX8025 > 0
	CPU_SR_ALLOC();
	OS_CRITICAL_ENTER();//进入临界区
	gRtcSecond = time;
	OS_CRITICAL_EXIT();	//退出临界区
#else
	//RTC_WaitForLastTask();
	//RTC_SetCounter(time);
	//RTC_WaitForLastTask();
#endif
}

u32 RtcGetTime(void)
{
#if RX8025 > 0
	u32 second;

	CPU_SR_ALLOC();

	DRV_LedCtl(LED0_ID, LED_ON);	// Modified by m001602

	OS_CRITICAL_ENTER();//进入临界区
	second = gRtcSecond;
	OS_CRITICAL_EXIT();	//退出临界区

	#if 0
	LED0=!LED0;		// Modified by m001602
	#else
	DRV_LedCtl(LED0_ID, LED_OFF);
	#endif
	
	return second;
#else
	//return RTC_GetCounter();
#endif
}
int diffSysSecond(u32 second)
{
	return  second - RtcGetTime();
}

//年月日变为从2000年到现在的秒数
const u16 md[]={0,31,59,90,120,151,181,212,243,273,304,334,365};
const u16 md1[]={0,31,60,91,121,152,182,213,244,274,305,335,366};
u32 DataTimeToSecond(DateTimeType dt)
{
	u32 day,s;
	
	if(dt.year<1) return 0x0;
	day=1+dt.year*365+(dt.year-1)/4;

	if(dt.year%4!=0){
		day+=md[dt.month-1];
	}else{
		day+=md1[dt.month-1];
	}
	day+=(dt.day-1);

	s=day*24*3600;
	s+=dt.hour*3600;
	s+=dt.minute*60;
	s+=dt.second;

	return s;
}

DateTimeType SecondToDataTime(u32 second)
{
	DateTimeType dt;
	u32 day,i,dpy;

	day=second/(24*3600);							//总天数
	for(i=0;i<100;i++){
		if(i%4!=0){dpy=365;}
		else{dpy=366;}

		if(day<dpy){break;}
		else{day-=dpy;}
	}
	dt.year=i;										//年
	second-=(dt.year*365+(dt.year-1)/4+1)*24*3600;	//去除前几年秒数
	
	day=second/(24*3600);							//不足一年的天数
	if(dt.year%4!=0){
		for(i=1;i<13;i++){
			if(day<md[i]){
				second-=md[i-1]*3600*24;			//前几月秒数
				day-=md[i-1];						//前几月天数
				break;
			}
		}
	}
	else{
		for(i=1;i<13;i++){
			if(day<md1[i]){
				second-=md1[i-1]*3600*24;
				day-=md1[i-1];
				break;
			}
		}
	}

	dt.month=i;
	dt.day=day+1;									//号数
	second-=(dt.day-1)*3600*24;
	dt.hour=second/3600;
	second%=3600;
	dt.minute=second/60;
	dt.second=second%60;
		
	return dt;
}

//s=y-1+[(y-1)/4]-[(y-1)/100]+[(y-1)/400]+C
//w=s%7
//y年
//c当年天数
u8 CalWeek(DateTimeType Dt)
{
	u32 y,c;
		
	y=Dt.year+2000;
	if((y%4==0 || y%400==0) && y%100!=0){
		c=md1[Dt.month-1]+Dt.day;
	}else{
		c=md[Dt.month-1]+Dt.day;
	}

	 return (y-1+((y-1)/4)-((y-1)/100)+((y-1)/400)+c)%7;
}

/*****************************************************************************************
函数名称:      INT8U GetMaxDay(INT16U year, INT8U month)
功能说明:      计算每月天数
输入参数:      
输出参数:      
其它说明:      
*****************************************************************************************/
u8 GetMaxDay(u16 year, u8 month)
{
	if(month == 4 || month == 6 || month == 9 || month == 11)
	{
		return 30;
	}
	else if (month == 2)
	{
		if(((year%4) == 0 && (year%100) != 0) || (year%400) == 0)
		{
			return 29;
		}
		else
		{
			return 28;
		}
	}
	else
		return 31;
}



int DateTimeCmp(DateTimeType *pdatetime1, DateTimeType *pdatetime2)
{
	if(pdatetime1->year > pdatetime2->year)
	{
		return 1;
	}
	else if(pdatetime1->year < pdatetime2->year)
	{
		return -1;
	}

	if(pdatetime1->month > pdatetime2->month)
	{
		return 1;
	}
	else if(pdatetime1->month < pdatetime2->month)
	{
		return -1;
	}

	if(pdatetime1->day > pdatetime2->day)
	{
		return 1;
	}
	else if(pdatetime1->day < pdatetime2->day)
	{
		return -1;
	}

	if(pdatetime1->hour > pdatetime2->hour)
	{
		return 1;
	}
	else if(pdatetime1->hour < pdatetime2->hour)
	{
		return -1;
	}

	if(pdatetime1->minute > pdatetime2->minute)
	{
		return 1;
	}
	else if(pdatetime1->minute < pdatetime2->minute)
	{
		return -1;
	}

	if(pdatetime1->second > pdatetime2->second)
	{
		return 1;
	}
	else if(pdatetime1->second < pdatetime2->second)
	{
		return -1;
	}

	return 0;
}

void GetDateTime(DateTimeType *pDateTime)
{
	*pDateTime = SecondToDataTime(RtcGetTime());
}

int DateTimeDayCmp(DateTimeType *pDateTime, ZJTimeType *pZJTime)
{
	if(pDateTime->year > pZJTime->year)
	{
		return 1;
	}
	else if(pDateTime->year == pZJTime->year)
	{
		if(pDateTime->month > pZJTime->month)
		{	
			return 1;
		}
		else if(pDateTime->month == pZJTime->month)
		{
			if(pDateTime->day > pZJTime->day)
			{
				return 1;
			}
			else if(pDateTime->day == pZJTime->day)
			{
				return 0;
			}
			else
			{
				return -1;
			}
		}
		else
		{
			return -1;
		}
		
	}
	else
	{
		return -1;
	}
}

void DateTimeAddMin(DateTimeType *pdatetime, u16 min)
{
	u16 num;

	num = pdatetime->minute + min;
	pdatetime->minute = num % 60;
	num = num / 60;
	if(!num)
	{
		return ;
	}
	num += pdatetime->hour;
	pdatetime->hour = num%24;
	num = num/24;
	if(!num)
	{
		return ;
	}
	while(num--)
	{
		pdatetime->day++;
		if(pdatetime->day > GetMaxDay(pdatetime->year + 2000, pdatetime->month))
		{
			pdatetime->day = 1;
			pdatetime->month++;
			if(pdatetime->month >= 13)
			{
				pdatetime->year++;
				pdatetime->month = 1;
			}
		}
	}
}

void DateTimeAddMonth(DateTimeType *pDateTime, u8 month)
{
	pDateTime->month += month;
	
	if(pDateTime->month > 12)
	{
		pDateTime->year += (pDateTime->month/12);
		pDateTime->month = pDateTime->month%12;
	}	
}

void DateTimeDecHour(DateTimeType *pdatetime)
{
	if(pdatetime->hour == 0)
	{
		pdatetime->hour = 23;
		pdatetime->day--;
		if(pdatetime->day == 0)
		{
			pdatetime->month--;
			if(pdatetime->month == 0)
			{
				pdatetime->year--;
				pdatetime->month = 12;
			}
			pdatetime->day = GetMaxDay(pdatetime->year + 2000, pdatetime->month);
		}		
	}
	else
	{
		pdatetime->hour--;
	}	
}

void DateTimeDecDay(DateTimeType *pdatetime)
{
	pdatetime->day--;
	if(pdatetime->day == 0)
	{
		pdatetime->month--;
		if(pdatetime->month == 0)
		{
			pdatetime->year--;
			pdatetime->month = 12;
		}
		pdatetime->day = GetMaxDay(pdatetime->year + 2000, pdatetime->month);
	}
}

u16 GetDaysByDate(u16 year, u8 month, u8 day)
{
	u16 days;
	u16 i;
	u8 j;

	days = 0;
	for(i = 2000; i < year; i++)
	{
		if(((i%4) == 0 && (i%100) != 0) || (i%400) == 0)
			days += 366;
		else
			days += 365;
	}
	for(j = 1; j < month; j++)
	{
		days += GetMaxDay(year, j);
	}
	days += day;
	return days;
}

u32 GetHoursByDateTime(DateTimeType *pdatetime)
{
	u32 hour;

	hour = GetDaysByDate(pdatetime->year + 2000, pdatetime->month, pdatetime->day);
	hour *= 24;
	return hour + pdatetime->hour;
}

u32 GetMinutesByDateTime(DateTimeType *pdatetime)
{
	u32 minute;

	minute = GetDaysByDate(pdatetime->year + 2000, pdatetime->month, pdatetime->day);
	minute = minute*24*60;

	return minute + pdatetime->hour*60 + pdatetime->minute;
}

void GetDateByDays(DateTimeType *pDateTime, u32 days)
{
	u8 j;
	u16 i;
	u32 tmpdays, predays;
	
	pDateTime->year = 00;
	pDateTime->month = 1;
	pDateTime->day = 1;
	pDateTime->hour = 0;
	pDateTime->minute = 0;
	pDateTime->second = 0;

	if(days == 0)
	{		
		return ;
	}
	tmpdays = 0;
	i = 2000;
	predays = tmpdays;
	while(1)
	{
		if(((i%4) == 0 && (i%100) != 0) || (i%400) == 0)
			tmpdays += 366;
		else
			tmpdays += 365;

		if(tmpdays >= days)
		{
			break;
		}
		predays = tmpdays;
		i++;

		if(i >= 3000)
		{
			return ;
		}
	}

	pDateTime->year = i - 2000;
	
	days = days - predays;

	tmpdays = 0;
	predays = tmpdays;
	j = 1;
	while(1)
	{
		tmpdays += GetMaxDay(i, j);
		if(tmpdays >= days)
		{
			break;
		}
		predays = tmpdays;
		j++;
	}
	pDateTime->month = j;
	
	days = days - predays;

	pDateTime->day = days;

	return ;
}

void GetDateTimeByHours(DateTimeType *pdatetime, u32 hours)
{
	u32  days;

	days = hours/24;

	GetDateByDays(pdatetime, days);
	
	pdatetime->hour = hours%24;
	
	return ;
}

void GetDateTimeByMinutes(DateTimeType *pdatetime, u32 minutes)
{
	u32  hours;

	hours = minutes / 60;
	
	GetDateTimeByHours(pdatetime, hours);
	pdatetime->minute = minutes % 60;

	return ;
}

u8 IsDateTimeValid(DateTimeType *pDateTime)
{
	if(DateTimeCmp(pDateTime, (DateTimeType *)&MinDateTime) >= 0 && DateTimeCmp(pDateTime, (DateTimeType *)&MaxDateTime) <= 0 )
	{
		return TRUE;
	}
	return FALSE;
}

void ZJTimeAddMinute(ZJTimeType *pZJTime, u8 minute)
{
	u16 num;

	num = pZJTime->minute + minute;
	pZJTime->minute = num % 60;
	num = num / 60;
	if(!num)
	{
		return ;
	}
	num += pZJTime->hour;
	pZJTime->hour = num%24;
	num = num/24;
	if(!num)
	{
		return ;
	}
	while(num--)
	{
		pZJTime->day++;
		if(pZJTime->day > GetMaxDay(pZJTime->year+2000, pZJTime->month))
		{
			pZJTime->day = 1;
			pZJTime->month++;
			if(pZJTime->month > 12)
			{
				pZJTime->year++;
				pZJTime->month = 1;
			}
		}
	}
}

void ZJTimeAddDay(ZJTimeType *pZJTime, u8 day)
{
	u8 monthDays;
	
	monthDays = GetMaxDay(pZJTime->year + 2000, pZJTime->month);
	if(pZJTime->day+day > monthDays)
	{
		pZJTime->day = pZJTime->day + day - monthDays;
		pZJTime->month++;
		if(pZJTime->month > 12)
		{
			pZJTime->month = 1;
			
			pZJTime->year++;
		}
	}
	else
	{
		pZJTime->day += day;
	}
}

void ZJTimeAddMonth(ZJTimeType *pZJTime, u8 month)
{
	
	if(pZJTime->month+month > 12)
	{
		pZJTime->month = pZJTime->month+month-12;
		
		pZJTime->year++;
	}
	else
	{	
		pZJTime->month += month;
	}
}
