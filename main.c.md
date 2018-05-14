#include "DevId.h"
#include "delay.h"
#include "Private.h"
#include "console.h"

#include "UartDriver.h"
#include "LedDriver.h"
#include "RccBusPeriphDriver.h"
#include "SysCfgDriver.h"
#include "TimerDriver.h"

#include "config.h"

#include "board.h"
#include "TaskFramework.h"

#include "stm32f4xx_can.h"

#define STM32_M4_PIN_GRP_NUM		8

/*******************************************************************************
* Function Name 	: DRV_GpioPinRccCfg
* Description		: M4系列所有GPIO管脚的时钟全部使能
* Input 			: None
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void DRV_GpioPinRccCfg(void)
{
	u32 i = 0; 

	for (i = 0; i <= STM32_M4_PIN_GRP_NUM; i++)
	{
		// GPIO的所有管脚时钟总线均为RCC_AHB1
		DRV_RccBusPeriphClockCtl(RCC_AHB1, (1 << i), ENABLE);
	}
}

/*******************************************************************************
* Function Name 	: DRV_SysInit
* Description		: 硬件初始化
* Input 			: None
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void DRV_SysInit(void)
{
	UART_CFG stUartCfg = {0};
	s32 s32Ret = 0;
	u32 u32Tmp = 0;

	// 初始化USART1 -> UART0_ID, USART3 -> UART2_ID
	u16 a_u16UartId[] = {UART0_ID, UART1_ID, UART2_ID, UART5_ID};	
	u32 a_u32Baud[] = {921600, 57600, 57600, 57600};	
	u32 i = 0;
	
	// 初始化所有UART
	for (i = 0; i < ITEM_OF(a_u16UartId); i++)
	{
		stUartCfg.u32BaudRate = a_u32Baud[i];
		stUartCfg.u8WordLength = 8;
		stUartCfg.u8StopBits = UART_StopBits_1;
		stUartCfg.u8Parity = PARITY_NONE;
		s32Ret = DRV_UartInit(a_u16UartId[i], &stUartCfg);
		if (s32Ret < 0)
		{
			ERR_TRACE;
			return ;
		}
	}	

	#if 1
	// 设置接收事件
	u32Tmp = 1;
	s32Ret = DRV_UartCtl(UART5_ID, SET_UART_DMA_TX, &u32Tmp, NULL);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}
	#endif

	//Uart6Init(CONSOLE_BPS, USART_Parity_No,USART_StopBits_1);
	
	//CAN1Init(CAN_SJW_1tq,CAN_BS2_6tq,CAN_BS1_7tq,6,CAN_Mode_Normal);//CAN初始化环回模式,波特率500Kbps 
	CAN1Init(CAN_SJW_1tq,CAN_BS2_6tq,CAN_BS1_7tq,60,CAN_Mode_Normal);//CAN初始化环回模式,波特率500Kbps 

	// 所有的Led初始化
	DRV_LedInit();

	// 所有的硬件通用定时器初始化
	DRV_GpTimerInit();
}

int main(void)
{
	u32 i = 0;

	u8 u8SendBuf[10] = {0x0A, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09};
	//u8 u8SendBuf[15] = "UART2 DMA Send";

#if IAP_APP > 0
	IAP_Set();
#endif
		
	NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);//中断分组配置
		
#if PRINT_EN>0
	//console_init();
#endif

	// 延时初始化
	delay_init(168);

	// M4所有GPIO管脚的时钟全部使能
	DRV_GpioPinRccCfg();

	// 不依赖操作系统的串口初始化
	DRV_ExUartInit();

	DRV_ExPrintf("\r\nAPP start ...\r\n"); 
	
	DRV_ExPrintf("software version: ");
	for (i = 0; i < ITEM_OF(g_SoftVersion); i++)
	{
		DRV_ExPrintf("%c", g_SoftVersion[i]);
	}
	DRV_ExPrintf("\r\n");

	DRV_SysInit();

	PrintTaskTableSize();

	//DRV_Printf("DMA Tx\r\n");

	#if 1
	for (;;)
	{
		DRV_UartSend(UART5_ID, u8SendBuf, 10);
		BareDelayMS(300);
	}
	#endif

	os_start();
}




