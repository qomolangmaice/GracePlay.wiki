#include "syslib.h"
#include "console.h"
#include "delay.h"
#include "DevId.h"
#include "Private.h"
#include "includes.h"
#include "os.h"
#include "os_app_hooks.h"

#include "UartDriver.h"
#include "SysCfgDriver.h"
#include "DmaUartDriver.h"

#include "ModbusPublic.h"

//#define THIS_MODULE UART_MAJOR

#define UART_RX_EVENT_FLAG			0x01
OS_FLAG_GRP	g_stUartRxFlagGrp;					// 定义一个全局事件标志组, 可处理所有事件

#define UART1_DMA_RX_EVENT_FLAG		0x02
OS_FLAG_GRP	g_stUart1DmaRxFlagGrp;				// 定义一个全局事件标志组, 可处理所有事件

#define UART5_DMA_RX_EVENT_FLAG		0x03
OS_FLAG_GRP	g_stUart5DmaRxFlagGrp;				// 定义一个全局事件标志组, 可处理所有事件

u8 g_u8UartRxBuf[6][256] = {0};

void UartRx(u16 u16UartId, OS_FLAG_GRP *pstFlagGrp, u32 u32Flag)
{
	OS_ERR err;
	u16 u16RxLen = 256;
    u8  *pu8Data = NULL;
	s32  i32Ret = 0;
	u8  u8PortNo = ID_TO_MINOR(u16UartId);

	pu8Data = g_u8UartRxBuf[u8PortNo];

	#if 1
	//等待事件标志组
	OSFlagPend((OS_FLAG_GRP*)pstFlagGrp,
			   (OS_FLAGS	)u32Flag,
	     	   (OS_TICK     )0,		//  延时为0，表示死等，直到特定事件标志位置起来
			   (OS_OPT	    )(OS_OPT_PEND_FLAG_SET_ALL + OS_OPT_PEND_FLAG_CONSUME),
			   (CPU_TS*     )0,
			   (OS_ERR *)&err);
	#endif
	
	i32Ret = DRV_UartRead(u16UartId, pu8Data, u16RxLen);
    if(i32Ret < 0)
    {
        printf("<%s>-uart%.1x read error! i32Ret = %d\r\n", __FUNCTION__, ID_TO_MINOR(u16UartId), i32Ret);
        return ;
    }
    if(i32Ret > 0)
    {
        printf("<%s>-uart%.1x rx %d data: \r\n", __FUNCTION__, ID_TO_MINOR(u16UartId), i32Ret);

		PrintFrameData(pu8Data, i32Ret);	
    } 
}

void UartTx(u16 u16UartId, u8 *pu8TxBuf, u16 u16Length)
{
	s32  s32Ret = 0;
	
	s32Ret = DRV_UartSend(u16UartId, pu8TxBuf, u16Length);
	if(s32Ret < 0)
    {
        DRV_Printf("<%s>-uart%.1x send error! s32Ret = %d\r\n", __FUNCTION__, ID_TO_MINOR(u16UartId), s32Ret);
        return ;
    }
    if(s32Ret > 0)
    {
        DRV_Printf("<%s>-uart%.1x Tx %d data --> \r\n", __FUNCTION__, ID_TO_MINOR(u16UartId), s32Ret);

		PrintFrameData(pu8TxBuf, s32Ret);	
    } 
}

void TaskUart(void *p_data)
{
	OS_ERR err;
	u32 u32Tmp = 0;
	s32  i32Ret = 0;

    DEBUG_TRACE;

	//创建一个全局的事件标志组
	OSFlagCreate((OS_FLAG_GRP*)&g_stUartRxFlagGrp, 				//指向事件标志组
				 (CPU_CHAR*   )"Uart Rx Event Flags",			//名字
				 (OS_FLAGS	  )INIT_EVENTS_FLAGS_VALUE, 		//事件标志组初始值
				 (OS_ERR *)&err);								//错误码

	// 设置接收事件
	u32Tmp = UART_RX_EVENT_FLAG;
	i32Ret = DRV_UartCtl(UART0_ID, SET_UART_RECV_EVENT, &u32Tmp, (OS_FLAG_GRP*)&g_stUartRxFlagGrp);
	if (i32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}

    while(1)
    {
		DEBUG_TRACE;

		UartRx(UART0_ID, &g_stUartRxFlagGrp, UART_RX_EVENT_FLAG);

		DEBUG_TRACE;
    }  
}


void TaskDmaUart1(void *p_data)
{
	UART_CFG stUartCfg = {0};
	s32 s32Ret = 0;
	u32 u32Tmp = 0;
	u16 u16UartId = UART1_ID;

	u8 u8SendBuf[] = {0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09};

	OS_ERR err;

	DEBUG_TRACE;

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
	stUartCfg.u32BaudRate = 57600;
	stUartCfg.u8WordLength = 8;
	stUartCfg.u8StopBits = UART_StopBits_1;
	stUartCfg.u8Parity = PARITY_NONE;
	s32Ret = DRV_UartInit(u16UartId, &stUartCfg);
	if (s32Ret < 0)
	{
		ERR_TRACE;
		return ;
	}

	// 设置DMA模式
	u32Tmp = 1;
	s32Ret = DRV_UartCtl(u16UartId, SET_UART_DMA_MODE, &u32Tmp, NULL);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}

	// !!! 注意: 一定要在设置完串口为DMA方式接收后，再设置DMA接收事件
	//创建一个全局的事件标志组
	OSFlagCreate((OS_FLAG_GRP*)&g_stUart1DmaRxFlagGrp,			//指向事件标志组
				 (CPU_CHAR*   )"Uart1 Dma Rx Event Flags",		//名字
				 (OS_FLAGS	  )INIT_EVENTS_FLAGS_VALUE, 		//事件标志组初始值
				 (OS_ERR *)&err);								//错误码

	// 设置接收事件
	u32Tmp = UART1_DMA_RX_EVENT_FLAG;
	s32Ret = DRV_UartCtl(u16UartId, SET_UART_RECV_EVENT, &u32Tmp, (OS_FLAG_GRP*)&g_stUart1DmaRxFlagGrp);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}

	#ifdef UART_DMA_TX
	
	while(1)
	{
		UartTx(u16UartId, u8SendBuf, ITEM_OF(u8SendBuf));

		API_OSTimeDly(50);
	}
	
	#else
	
	while(1)
    {
		UartRx(u16UartId, &g_stUart1DmaRxFlagGrp, UART1_DMA_RX_EVENT_FLAG);

		#if 0
		API_OSTimeDly(5);
		#endif
    } 

	#endif
}


void TaskDmaUart5(void *p_data)
{
	UART_CFG stUartCfg = {0};
	s32 s32Ret = 0;
	u32 i = 0;
	u32 u32Tmp = 0;
	u16 u16UartId = UART5_ID;

	u8 u8SendBuf[] = {0x09, 0x08, 0x07, 0x06, 0x05, 0x04, 0x03, 0x02, 0x01, 0x00};

	OS_ERR err;

	DEBUG_TRACE;

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
	stUartCfg.u32BaudRate = 57600;
	stUartCfg.u8WordLength = 8;
	stUartCfg.u8StopBits = UART_StopBits_1;
	stUartCfg.u8Parity = PARITY_NONE;
	s32Ret = DRV_UartInit(u16UartId, &stUartCfg);
	if (s32Ret < 0)
	{
		ERR_TRACE;
		return ;
	}

	// 设置DMA模式
	u32Tmp = 1;
	s32Ret = DRV_UartCtl(u16UartId, SET_UART_DMA_MODE, &u32Tmp, NULL);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}

	// !!! 注意: 一定要在设置完串口为DMA方式接收后，再设置DMA接收事件
	//创建一个全局的事件标志组
	OSFlagCreate((OS_FLAG_GRP*)&g_stUart5DmaRxFlagGrp,				//指向事件标志组
				 (CPU_CHAR*   )"Uart5 Dma Rx Event Flags",			//名字
				 (OS_FLAGS	  )INIT_EVENTS_FLAGS_VALUE, 		//事件标志组初始值
				 (OS_ERR *)&err);								//错误码

	// 设置接收事件
	u32Tmp = UART5_DMA_RX_EVENT_FLAG;
	s32Ret = DRV_UartCtl(u16UartId, SET_UART_RECV_EVENT, &u32Tmp, (OS_FLAG_GRP*)&g_stUart5DmaRxFlagGrp);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}

	#ifdef UART_DMA_TX
	
	while(1)
	{
		UartTx(u16UartId, u8SendBuf, ITEM_OF(u8SendBuf));

		API_OSTimeDly(50);
	}
	
	#else
	
	while(1)
    {
		UartRx(u16UartId, &g_stUart5DmaRxFlagGrp, UART5_DMA_RX_EVENT_FLAG);

		#if 0
		API_OSTimeDly(5);
		#endif
    }  
	
	#endif	

}




