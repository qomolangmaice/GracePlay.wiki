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

void UartRx(u16 u16UartId)
{
	OS_ERR err;
	u16 u16RxLen = 256;
    u8  *pu8Data = NULL;
	s32  i32Ret = 0;

	pu8Data = (u8 *)safe_malloc(u16RxLen);
	if(NULL == pu8Data)
    {
        printf("safe_malloc err\r\n");
        return ;
    }
	
	//等待事件标志组
	//printf("line:%d, stUartRxEventFlags.Flags: %d\r\n", __LINE__, g_stUartRxFlagGrp.Flags);
	OSFlagPend((OS_FLAG_GRP*)&g_stUartRxFlagGrp,
			   (OS_FLAGS	)UART_RX_EVENT_FLAG,
	     	   (OS_TICK     )0,		//  延时为0，表示死等，直到特定事件标志位置起来
			   (OS_OPT	    )(OS_OPT_PEND_FLAG_SET_ALL + OS_OPT_PEND_FLAG_CONSUME),
			   (CPU_TS*     )0,
			   (OS_ERR *)&err);
	//printf("line:%d, stUartRxEventFlags.Flags: %d\r\n", __LINE__, g_stUartRxFlagGrp.Flags);

	i32Ret = DRV_UartRead(u16UartId, pu8Data, u16RxLen);
    if(i32Ret < 0)
    {
        printf("<%s>-uart%.1x read error! i32Ret = %d\r\n", __FUNCTION__, ID_TO_MINOR(u16UartId), i32Ret);
        safe_free(pu8Data);
        return ;
    }
    if(i32Ret > 0)
    {
        printf("<%s>-uart%.1x rx %d data: ", __FUNCTION__, ID_TO_MINOR(u16UartId), i32Ret);

		PrintFrameData(pu8Data, i32Ret);	
    } 
	safe_free(pu8Data);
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

		UartRx(UART0_ID);

		DEBUG_TRACE;
    }  
}


void TaskDmaUart(void *p_data)
{
	UART_CFG stUartCfg = {0};
	s32 s32Ret = 0;
	u32 i = 0;
	u32 u32Tmp = 0;
	u16 a_u16UartId[] = {UART1_ID, UART5_ID};	
	u32 a_u32Baud[] = {57600, 57600};
	
	u8 u8SendBuf[] = {0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09};
	u8 u8TxBuf[] = {0x09, 0x08, 0x07, 0x06, 0x05, 0x04, 0x03, 0x02, 0x01, 0x00};

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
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
	// 设置DMA发送
	u32Tmp = 1;
	s32Ret = DRV_UartCtl(UART1_ID, SET_UART_DMA_TX, &u32Tmp, NULL);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}
	#endif

	#if 1
	// 设置DMA发送
	u32Tmp = 1;
	s32Ret = DRV_UartCtl(UART5_ID, SET_UART_DMA_TX, &u32Tmp, NULL);
	if (s32Ret != DRV_OK)
	{
		ERR_TRACE;
		return ;
	}
	#endif

	while(1)
	{
		#if 1
		UartTx(UART1_ID, u8SendBuf, ITEM_OF(u8SendBuf));
		delay_ms(50);
		#endif
		
		#if 1
		UartTx(UART5_ID, u8TxBuf, ITEM_OF(u8TxBuf));
		delay_ms(50);
		#endif

		#if 0
		Uart6DMASendNByte(u8SendBuf, 10);
		BareDelayMS(300);
		#endif

		#if 0
		DRV_DmaUartTx(5, u8TxBuf, 10);
		BareDelayMS(300);
		#endif

		API_OSTimeDly(50);
	}

}



