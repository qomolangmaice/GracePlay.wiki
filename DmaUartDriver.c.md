/****************************************************************************
File name	: DmaUartDriver.c
Author		: m001602
Version		: V1.0	
Date		: 2018.05.10
Description	: 串口DMA驱动
Others		: 无
History		:
****************************************************************************/
#ifdef __cplusplus
extern "C" {
#endif

#include "typedef.h"
#include "stdarg.h"
#include <stdio.h>
#include <string.h>

#include "delay.h"
#include "syslib.h"
#include "DevId.h"
#include "Private.h"
#include "DriverConfig.h"

#include "GpioDriver.h"
#include "UartDriver.h"
#include "SysCfgDriver.h"
#include "RccBusPeriphDriver.h"
#include "DmaUartDriver.h"

#include "stm32f4xx_dma.h"
#include "stm32f4xx_usart.h"

#define DMA_Stream0_IT_MASK     (uint32_t)(DMA_LISR_FEIF0 | DMA_LISR_DMEIF0 | \
											   DMA_LISR_TEIF0 | DMA_LISR_HTIF0 | \
											   DMA_LISR_TCIF0)
	
#define DMA_Stream1_IT_MASK     (uint32_t)(DMA_Stream0_IT_MASK << 6)
#define DMA_Stream2_IT_MASK     (uint32_t)(DMA_Stream0_IT_MASK << 16)
#define DMA_Stream3_IT_MASK     (uint32_t)(DMA_Stream0_IT_MASK << 22)
#define DMA_Stream4_IT_MASK     (uint32_t)(DMA_Stream0_IT_MASK | (uint32_t)0x20000000)
#define DMA_Stream5_IT_MASK     (uint32_t)(DMA_Stream1_IT_MASK | (uint32_t)0x20000000)
#define DMA_Stream6_IT_MASK     (uint32_t)(DMA_Stream2_IT_MASK | (uint32_t)0x20000000)
#define DMA_Stream7_IT_MASK     (uint32_t)(DMA_Stream3_IT_MASK | (uint32_t)0x20000000)

typedef struct 
{
	OS_FLAG_GRP  *pstUartRxEventFlagsGrp;	/* 接收任务事件标志组 	*/ 
    u32  u32RxEventFlag;					/* 接收事件标志	   	*/
	u8   u8RxEventEnable;					/* 接收事件使能 */

	u8  *pu8TxBuf;							/* 发送环形缓冲区	   	*/
    u16  u16TxBufLen;						/* 发送环形缓冲区长度	*/
    u16  u16TxHead;							/* 发送环形缓冲区头索引	*/
    u16  u16TxTail;							/* 发送环形缓冲区尾索引	*/
	u16  u16TxNeedLen;						/* 需要发送的长度	*/
	
    u8  *pu8RxBuf;							/* 接收环形缓冲区	   	*/
    u16  u16RxBufLen;						/* 接收环形缓冲区长度	*/
    u16  u16RxHead;							/* 接收环形缓冲区头索引	*/
    u16  u16RxTail;							/* 接收环形缓冲区尾索引	*/

	u8   u8InSending;						/* 当前发送状态 */
    u8   u8InReading;						/* 当前接收状态 */
} DMA_UART_PORT_INFO;
DMA_UART_PORT_INFO stDmaUartPort[UART_PORT_NUM] = {{NULL},{NULL},{NULL},{NULL},{NULL},{NULL}};

static const u32 USART_BASE_REG[UART_PORT_NUM] = {USART1_BASE, USART2_BASE, USART3_BASE, UART4_BASE, UART5_BASE, USART6_BASE};

// 基于STM32的UART库对串口的序号抽象接口
#define pstUsart(PortNo)           ((USART_TypeDef *)(USART_BASE_REG[PortNo]))

// 串口接收的DMA数据流和通道配置表
static const DMA_CFG_ST g_stUartRxDmaCfg[UART_PORT_NUM][2] = 
{
/* USART1 */ {{DMA2_Stream2, DMA_Channel_4}, {DMA2_Stream5, DMA_Channel_4}},
/* USART2 */ {{DMA1_Stream5, DMA_Channel_4}, {NULL		  , 0			 }},
/* USART3 */ {{DMA1_Stream1, DMA_Channel_4}, {NULL		  , 0			 }},
/* UART4 */  {{DMA1_Stream2, DMA_Channel_4}, {NULL		  , 0			 }},
/* UART5 */  {{DMA1_Stream0, DMA_Channel_4}, {NULL		  , 0			 }},
/* USART6 */ {{DMA2_Stream1, DMA_Channel_5}, {DMA2_Stream2, DMA_Channel_5}},
};

// 串口发送的DMA数据流和通道配置表
static const DMA_CFG_ST g_stUartTxDmaCfg[UART_PORT_NUM][2] = 
{
/* USART1 */ {{DMA2_Stream7, DMA_Channel_4}, {NULL		  , 0			 }},
/* USART2 */ {{DMA1_Stream6, DMA_Channel_4}, {NULL		  , 0			 }},
/* USART3 */ {{DMA1_Stream3, DMA_Channel_4}, {NULL		  , 0			 }},
/* UART4 */  {{DMA1_Stream4, DMA_Channel_4}, {NULL		  , 0			 }},
/* UART5 */  {{DMA1_Stream7, DMA_Channel_4}, {NULL		  , 0			 }},
/* USART6 */ {{DMA2_Stream6, DMA_Channel_5}, {DMA2_Stream7,	DMA_Channel_5}},
};

// DMA发送完成中断标志位
static const u32 g_u32TxDoneIntFlag[UART_PORT_NUM][2] = 
{
/* USART1 */ {DMA_IT_TCIF7, 0},
/* USART2 */ {DMA_IT_TCIF6, 0},
/* USART3 */ {DMA_IT_TCIF3, 0},
/* UART4 */  {DMA_IT_TCIF4, 0},
/* UART5 */  {DMA_IT_TCIF7, 0},
/* USART6 */ {DMA_IT_TCIF6, DMA_IT_TCIF7},
};

/* 定义串口中断通道数组(存放各个串口中断源) */
static const u8 g_u8DMAStream_IRQChannel[UART_PORT_NUM][2] = 
{
/* USART1 */ {DMA2_Stream7_IRQn, 0},
/* USART2 */ {DMA1_Stream6_IRQn, 0},
/* USART3 */ {DMA1_Stream3_IRQn, 0},
/* UART4 */	 {DMA1_Stream4_IRQn, 0},
/* UART5 */	 {DMA1_Stream7_IRQn, 0},
/* USART6 */ {DMA2_Stream6_IRQn, DMA2_Stream7_IRQn},
};

/*******************************************************************************
* Function Name 	: DRV_DmaUartTxEnable
* Description		: 串口DMA方式发送数据使能
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  u16TxLen: 发送数据长度
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_DmaUartTxEnable(u8 u8PortNo, u16 u16TxLen)  
{  
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);

	if ((NULL == pstDmaCfg) || (u8PortNo > 6))
	{
		return DRV_ERR1;
	}

	//关闭DMA传输 
	DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);						

	//确保DMA可以被设置	
	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	

	//数据传输量  
	DMA_SetCurrDataCounter(pstDmaCfg->pstDmaStream, u16TxLen);		

	//开启DMA传输   
	DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);					    

	return DRV_OK;
} 

/*******************************************************************************
* Function Name 	: DRV_InitUartDmaTxBuf
* Description		: 初始化串口的发送环形队列缓冲区
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR_NO_MEMORY
* Author			: 
* Others			: None
********************************************************************************/
static s32  DRV_InitUartDmaTxBuf(u8 u8PortNo)
{
    /* 第一次初始化需要申请pu8TxBuf资源 */
    if (NULL == stDmaUartPort[u8PortNo].pu8TxBuf)
    {
        stDmaUartPort[u8PortNo].u16TxBufLen = (u16)UART_DMA_BUF_SIZE;
        stDmaUartPort[u8PortNo].pu8TxBuf = (u8 *)safe_malloc(stDmaUartPort[u8PortNo].u16TxBufLen);
        if (NULL == stDmaUartPort[u8PortNo].pu8TxBuf)
        {
            ERR_TRACE;
            return DRV_ERR_NO_MEMORY;
        }
    }
	
    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_InitUartDmaRxBuf
* Description		: 初始化串口的接收环形队列缓冲区
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR_NO_MEMORY
* Author			: 
* Others			: None
********************************************************************************/
static s32  DRV_InitUartDmaRxBuf(u8 u8PortNo)
{
	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
	
    /* 第一次初始化需要申请pu8RxBuf资源 */
    if (NULL == stDmaUartPort[u8PortNo].pu8RxBuf)
    {
        stDmaUartPort[u8PortNo].u16RxBufLen = (u16)UART_DMA_BUF_SIZE;
        stDmaUartPort[u8PortNo].pu8RxBuf = (u8 *)safe_malloc(stDmaUartPort[u8PortNo].u16RxBufLen);
        //stDmaUartPort[u8PortNo].pu8RxBuf = (u8 *)pstUartPinCfg->pu8DmaRxBuf;
        if (NULL == stDmaUartPort[u8PortNo].pu8RxBuf)
        {
            ERR_TRACE;
            return DRV_ERR_NO_MEMORY;
        }
    }
	
    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_InitDmaUartRxInfo
* Description		: 初始化串口接收全局控制信息
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_InitDmaUartRxInfo(u8 u8PortNo)
{
	stDmaUartPort[u8PortNo].pstUartRxEventFlagsGrp = NULL;
    stDmaUartPort[u8PortNo].u32RxEventFlag = 0x0;
    stDmaUartPort[u8PortNo].u8RxEventEnable = NO;
	memset(stDmaUartPort[u8PortNo].pu8RxBuf, 0, stDmaUartPort[u8PortNo].u16RxBufLen);		// FIXME!! - 换成安全函数库
	stDmaUartPort[u8PortNo].u16RxHead = 0;
    stDmaUartPort[u8PortNo].u16RxTail = 0;
	
	printf("u16RxBufLen = %d\r\n",stDmaUartPort[u8PortNo].u16RxBufLen);
}

/*******************************************************************************
* Function Name 	: DRV_InitDmaUartTxInfo
* Description		: 初始化串口发送全局控制信息
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_InitDmaUartTxInfo(u8 u8PortNo)
{
	memset(stDmaUartPort[u8PortNo].pu8TxBuf, 0, stDmaUartPort[u8PortNo].u16TxBufLen);		// FIXME!! - 换成安全函数库
	stDmaUartPort[u8PortNo].u16TxHead = 0;
    stDmaUartPort[u8PortNo].u16TxTail = 0;
}

/*******************************************************************************
* Function Name 	: DRV_DmaUartRxInit
* Description		: 串口DMA方式接收数据初始化
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu32RxBuf: 接收缓冲区指针
					  u32DmaBufSize: DMA缓冲区大小
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_DmaUartRxInit(u8 u8PortNo, u8 *pu8RxBuf, u32 u32DmaBufSize)
{ 
	DMA_InitTypeDef  DMA_InitStructure;
	USART_TypeDef* USARTx = pstUsart(u8PortNo);

	static u8 au8RxFirstRunFlag[UART_PORT_NUM] = {0};

	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);

	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	if ((NULL == pstDmaCfg) || (NULL == pu8RxBuf))
	{
		return DRV_ERR1;
	}

	if (u8PortNo > 6)
	{
		return DRV_ERR2;
	}
	
	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
	if((u32)pstDmaCfg->pstDmaStream > (u32)DMA2)				// 得到当前stream是属于DMA2还是DMA1
	{
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA2, ENABLE);	// DMA2时钟使能 
	}
	else 
	{
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA1, ENABLE);	// DMA1时钟使能 
	}
	
	DMA_DeInit(pstDmaCfg->pstDmaStream);
	
	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	// 等待DMA可配置 

	DRV_InitUartDmaRxBuf(u8PortNo);
	
	if (au8RxFirstRunFlag[u8PortNo] == 0)	// 首次初始化
	{	
		au8RxFirstRunFlag[u8PortNo] = 1;
		DMA_InitStructure.DMA_Memory0BaseAddr 	= (u32)stDmaUartPort[u8PortNo].pu8RxBuf;			// DMA 接收数据原地址
		DMA_InitStructure.DMA_BufferSize 		= (u32)stDmaUartPort[u8PortNo].u16RxBufLen;			// 数据传输量 

		DRV_InitDmaUartRxInfo(u8PortNo);
	}
	else	// 非首次初始化
	{
		DMA_InitStructure.DMA_Memory0BaseAddr 	= (u32)pu8RxBuf;									// DMA 接收数据原地址
		DMA_InitStructure.DMA_BufferSize 		= u32DmaBufSize;									// 数据传输量 
	}

	/* 配置 DMA Stream */
	DMA_InitStructure.DMA_Mode 					= DMA_Mode_Circular;								// 使用循环模式 
	DMA_InitStructure.DMA_Channel 				= pstDmaCfg->u32DmaCh;  							// 通道选择
 	DMA_InitStructure.DMA_PeripheralBaseAddr 	= (u32)(&(USARTx->DR));								// DMA外设地 
 	DMA_InitStructure.DMA_DIR 					= DMA_DIR_PeripheralToMemory;						// 外设到存储器模式
 	DMA_InitStructure.DMA_PeripheralInc 		= DMA_PeripheralInc_Disable;						// 外设非增量模式
 	DMA_InitStructure.DMA_MemoryInc 			= DMA_MemoryInc_Enable;								// 存储器增量模式
 	DMA_InitStructure.DMA_PeripheralDataSize 	= DMA_PeripheralDataSize_Byte;						// 外设数据长度:8位
 	DMA_InitStructure.DMA_MemoryDataSize 		= DMA_MemoryDataSize_Byte;							// 存储器数据长度:8位
 	DMA_InitStructure.DMA_Priority 				= DMA_Priority_High;								// 高优先级
 	DMA_InitStructure.DMA_FIFOMode 				= DMA_FIFOMode_Disable;         					// FIFO模式
 	DMA_InitStructure.DMA_FIFOThreshold 		= DMA_FIFOThreshold_1QuarterFull;						// FIFO为满
 	DMA_InitStructure.DMA_MemoryBurst 			= DMA_MemoryBurst_Single;							// 存储器突发单次传输
 	DMA_InitStructure.DMA_PeripheralBurst 		= DMA_PeripheralBurst_Single;						// 外设突发单次传输
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);	// 初始化DMA Stream

	//使能串口的DMA接收
	USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Rx,ENABLE);  

	DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE); 

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_DmaUartTxInit
* Description		: 串口DMA中断方式发送数据初始化
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu32RxBuf: 发送缓冲区指针
					  u32DmaBufSize: DMA缓冲区大小
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_DmaUartTxInit(u8 u8PortNo, u8 *pu8TxBuf, u32 u32DmaBufSize)
{
    DMA_InitTypeDef DMA_InitStructure;
	USART_TypeDef* USARTx = pstUsart(u8PortNo);

	static u8 au8TxFirstRunFlag[UART_PORT_NUM] = {0};

	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);

	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	if ((NULL == pstDmaCfg) || (NULL == pu8TxBuf))
	{
		return DRV_ERR1;
	}

	if (u8PortNo > 6)
	{
		return DRV_ERR1;
	}

	// 1.使能DMA2时钟
	if((u32)pstDmaCfg->pstDmaStream > (u32)DMA2)// 得到当前stream是属于DMA2还是DMA1
	{
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA2, ENABLE);	// DMA2时钟使能 
	}
	else 
	{
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA1, ENABLE);	// DMA1时钟使能 
	}
	
	DMA_DeInit(pstDmaCfg->pstDmaStream);

	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	//等待DMA可配置 

	DRV_InitUartDmaTxBuf(u8PortNo);
	
	if (au8TxFirstRunFlag[u8PortNo] == 0)	// 首次初始化
	{	
		DMA_InitStructure.DMA_Memory0BaseAddr 	= (u32)stDmaUartPort[u8PortNo].pu8RxBuf;			// DMA 接收数据原地址
		DMA_InitStructure.DMA_BufferSize 		= (u32)stDmaUartPort[u8PortNo].u16RxBufLen;			// 数据传输量 
		DRV_InitDmaUartTxInfo(u8PortNo);
	}
	else	// 非首次初始化
	{
		DMA_InitStructure.DMA_Memory0BaseAddr 	= (u32)pu8TxBuf;									// DMA 接收数据原地址
		DMA_InitStructure.DMA_BufferSize 		= u32DmaBufSize;									// 数据传输量 
	}

	DMA_InitStructure.DMA_Mode 				  = DMA_Mode_Normal;									// 使用普通模式 
    DMA_InitStructure.DMA_Channel             = pstDmaCfg->u32DmaCh;              					// 配置DMA通道
    DMA_InitStructure.DMA_PeripheralBaseAddr  = (u32)(&(USARTx->DR));								// DMA外设地址
    DMA_InitStructure.DMA_DIR                 = DMA_DIR_MemoryToPeripheral;    						// 存储器到外设模式
    DMA_InitStructure.DMA_PeripheralInc       = DMA_PeripheralInc_Disable;    						// 外设地址是否自增
    DMA_InitStructure.DMA_MemoryInc           = DMA_MemoryInc_Enable;         						// 内存地址是否自增
    DMA_InitStructure.DMA_PeripheralDataSize  = DMA_PeripheralDataSize_Byte;      					// 目的数据带宽
    DMA_InitStructure.DMA_MemoryDataSize      = DMA_MemoryDataSize_Byte;      						// 源数据宽度
    DMA_InitStructure.DMA_Priority            = DMA_Priority_Medium;             					// DMA优先级
    DMA_InitStructure.DMA_FIFOMode            = DMA_FIFOMode_Disable;          						// FIFO模式/直接模式
    DMA_InitStructure.DMA_FIFOThreshold       = DMA_FIFOThreshold_1QuarterFull; 					// FIFO大小
    DMA_InitStructure.DMA_MemoryBurst         = DMA_MemoryBurst_Single;       						// 单次传输
    DMA_InitStructure.DMA_PeripheralBurst     = DMA_PeripheralBurst_Single;
	
	/* 3. 配置DMA */
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);
	
	if (au8TxFirstRunFlag[u8PortNo] == 0)
	{
		au8TxFirstRunFlag[u8PortNo] = 1;

		/* 4. 创建DMA发送中断，配置DMA中断优先级 */
		CreateInterrupt(g_u8DMAStream_IRQChannel[u8PortNo][u8GrpId], 0, 0, 2);

		/* 5.使能DMA中断 */
	    DMA_ITConfig(pstDmaCfg->pstDmaStream, DMA_IT_TC, ENABLE);

		/* 6.使能串口的DMA发送接口 */
		USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, ENABLE);
		
		/* 7.初始化默认开启DMA */                  
	    DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);
	}
	
	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_DmaUartTx
* Description		: 串口DMA方式发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu32RxBuf: 发送缓冲区指针
					  u16TxLen: 发送数据长度
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_DmaUartTx(u8 u8PortNo, u8 *pu8TxBuf, u16 u16TxLen) 
{
	u8 u8GrpId = 0;		// 暂时定为0
	u32 u32Cnt = 3;
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);
	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
	
	//printf("CurrDataCounter: %d\r\n", DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream));
	while(DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream))
	{
		--u32Cnt;
		BareDelayUS(10);
		if (u32Cnt == 0)
		{
			break;
		}
	}

	// 禁用DMA
	DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

	// 重新初始化DMA发送
	DRV_DmaUartTxInit(u8PortNo, pu8TxBuf, u16TxLen);

	//使能串口的DMA发送	
	USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, ENABLE);	

	//开始一次DMA传输！
	DRV_DmaUartTxEnable(u8PortNo, u16TxLen);		
}

/*******************************************************************************
* Function Name 	: DRV_SetDmaTxData
* Description		: DMA发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_SetDmaTxData(u8 u8PortNo, u16 u16Length)
{
    u32 i = 0;
    u16 u16Parity = 0x0000;
    u16 u16TxHead = 0;
    u8 *pu8TxDataTmp = NULL;

	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	/*	
	//DMA模式下暂时不考虑第九位的情况
    if (PARITY_MARK == g_ParityMode[u8PortNo])
    {
        u16Parity = 0x0100;
    }
    */ 
    pu8TxDataTmp = stDmaUartPort[u8PortNo].pu8TxBuf;
    u16TxHead = stDmaUartPort[u8PortNo].u16TxHead;

	//printf("u16Length: %d\r\n", u16Length);
    for(i = 0; i < u16Length; i++)       // 读取指定长度的数据
    {
        if(stDmaUartPort[u8PortNo].u16TxTail == u16TxHead) //发送FIFO中没有数据，则结束数据读取
        {
            break;
        } 

        pu8TxDataTmp[i] = u16Parity | stDmaUartPort[u8PortNo].pu8TxBuf[stDmaUartPort[u8PortNo].u16TxTail++];
        if(stDmaUartPort[u8PortNo].u16TxTail >= stDmaUartPort[u8PortNo].u16TxBufLen) // 发送FIFO发送指针指到FIFO末尾则将指针指向FIFO头
        {
            stDmaUartPort[u8PortNo].u16TxTail = 0;
        }
		//printf("%X ", pu8TxDataTmp[i]);
    }
	//printf("\r\n");

	//printf("pu8TxDataTmp: %s\r\n", pu8TxDataTmp);

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	// 串口DMA方式发送数据
    DRV_DmaUartTx(u8PortNo, pu8TxDataTmp, i);
}

/*******************************************************************************
* Function Name 	: DRV_PushTxData
* Description		: UART中断中发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
				  pu8TxBuf:发送数据首地址
				  u16Length:需要填充数据长度
* Output			: None
* Return			: >=0: 成功填入FIFO数据个数
* Author			: 
* Others			: None
********************************************************************************/
static u16 DRV_PushDmaTxData(u8 u8PortNo, u8 *pu8TxBuf, u16 u16Length)
{
    //u8  u8FirstFlag = 0;
    u16 i = 0, u16Cnt = 0, u16HeadTemp = 0;

	// 向发送环形缓冲区中添加数据
    for (i = 0; i < u16Length; i++)
    {
        //判断环形缓冲区是否满
        u16HeadTemp = stDmaUartPort[u8PortNo].u16TxHead + 1;
        if(u16HeadTemp >= stDmaUartPort[u8PortNo].u16TxBufLen)
        {
            u16HeadTemp = 0;
        }

        if(u16HeadTemp == stDmaUartPort[u8PortNo].u16TxTail)
        {
            break;
        }
        
        stDmaUartPort[u8PortNo].pu8TxBuf[stDmaUartPort[u8PortNo].u16TxHead] = pu8TxBuf[i];
        stDmaUartPort[u8PortNo].u16TxHead++;
        if (stDmaUartPort[u8PortNo].u16TxHead >= stDmaUartPort[u8PortNo].u16TxBufLen)
        {
            stDmaUartPort[u8PortNo].u16TxHead = 0;
        }
        u16Cnt++;
    }

	//DRV_UartSendEna(u8PortNo);

	// DMA方式发送数据
    DRV_SetDmaTxData(u8PortNo, u16Length);

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
    
    return u16Cnt;
}

/*******************************************************************************
* Function Name 	: DRV_DmaUartTx
* Description		: 串口DMA方式发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu32RxBuf: 发送缓冲区指针
					  u16TxLen: 发送数据长度
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_DmaUartSend(u8 u8PortNo, u8 *pu8TxBuf, u16 u16Length) 
{
	UINTPTR uvIntSave;
	//u32 u32Ret = DRV_OK;
	u16 u16SendLen = 0;
	u16 u16PushLen = 0;
	u32 u32MaxRunTime = 0;

	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	    /* 发送缓冲区未申请到内存 */
    if ((NULL == stDmaUartPort[u8PortNo].pu8TxBuf) || \
        (0 == stDmaUartPort[u8PortNo].u16TxBufLen) || \
        (UART_DMA_BUF_SIZE < (u32)(stDmaUartPort[u8PortNo].u16TxBufLen)))
    {
        ERR_TRACE;
        return DRV_ERR2;
    }

    /* 已经有任务在发送中 */
    uvIntSave = uniIntDisable(); 
    if (NO != stDmaUartPort[u8PortNo].u8InSending)
    {
        uniIntRestore(uvIntSave);
        //ERR_TRACE;
        return DRV_ERR3;
    }   
    stDmaUartPort[u8PortNo].u8InSending = YES; 

    //为了防止异常时出现while死循环，计算while循环最大执行次数，
    u32MaxRunTime = ((u16Length / stDmaUartPort[u8PortNo].u16TxBufLen) + 3);
    stDmaUartPort[u8PortNo].u16TxNeedLen = u16Length;
    while (stDmaUartPort[u8PortNo].u16TxNeedLen > 0)
    {
        //循环次数等于u32MaxRunTime，则认为异常退出循环
        if ((--u32MaxRunTime) == 0)
        {
            stDmaUartPort[u8PortNo].u8InSending = NO;
            uniIntRestore(uvIntSave);
            //ERR_TRACE;
            return DRV_ERR4;
        }

        /* 填充发送FIFO */
        u16SendLen = u16Length - stDmaUartPort[u8PortNo].u16TxNeedLen;
		
        u16PushLen = DRV_PushDmaTxData(u8PortNo, pu8TxBuf + u16SendLen, stDmaUartPort[u8PortNo].u16TxNeedLen);

        /* u16Length填充完毕，则退出函数，待中断中将FIFO数据发送出去 */
        stDmaUartPort[u8PortNo].u16TxNeedLen -= u16PushLen;
        if (stDmaUartPort[u8PortNo].u16TxNeedLen == 0)
        {
            stDmaUartPort[u8PortNo].u8InSending = NO;
            uniIntRestore(uvIntSave);
            return u16Length;
        }
        //uniIntRestore(uvIntSave);
        /* 等待硬件发送数据，满足当前需要填充数据个数 */
		/*
        	u32Ret = VOS_SemaP((stDmaUartPort[u8PortNo].TxSemID),0x0);
		if (VOS_OK != u32Ret)
		{
			ERR_TRACE;
		    return DRV_ERR5;
		}
    		*/
        //uvIntSave = uniIntDisable(); 
    }

    uniIntRestore(uvIntSave);

	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_DmaUartRx
* Description		: 串口DMA方式接收数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu8RxBuf: 接收缓冲区指针
					  u16TxLen: 接收数据长度
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_DmaUartRx(u8 u8PortNo, u8 *pu8RxBuf, u16 u16RxLen) 
{
	u16 u16Num = 0;
	u16 *pu16ReadEnd = 0;
	u8 *pu8RxData = NULL;
	UINTPTR    uvIntSave;
	u8 u8GrpId = 0;		// 暂时定为0
	u32 i = 0;
	u16	u16RecvLen = 0;
	static u8 u8FirstRunFlag = 0;

	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);

	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	/* 检验参数是否越界，越界返回错误 */
	if (u8PortNo >= UART_PORT_NUM || NULL == pstDmaCfg || NULL == pstDmaCfg || NULL == pu8RxBuf)
	{
		ERR_TRACE;
        return DRV_ERR1;
	}

	// 取数据时，因为会对环形缓冲区的指针进行操作，所以需要用局部变量代替，不能直接对全局变量进行操作
    pu8RxData = pu8RxBuf;

	// 在读取环形缓冲区中的数据时，tail一般是去追head
	pu16ReadEnd = &stDmaUartPort[u8PortNo].u16RxHead;

	uniIntRestore(uvIntSave);

	if (pstUartPinCfg->u8UartCommMode == POLLING_MODE || pstUartPinCfg->u8UartCommMode == IDLE_DMA_MODE)
	{
		// 更新环形缓冲区队列头索引
		stDmaUartPort[u8PortNo].u16RxHead = stDmaUartPort[u8PortNo].u16RxBufLen - DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream);

		// 环形缓冲区已经满了的特殊情况，FIFO从头开始
		if (stDmaUartPort[u8PortNo].u16RxHead < stDmaUartPort[u8PortNo].u16RxTail)	
		{
			u16RecvLen = stDmaUartPort[u8PortNo].u16RxBufLen - stDmaUartPort[u8PortNo].u16RxTail + stDmaUartPort[u8PortNo].u16RxHead;
		}
		else	// 环形缓冲区一直在填充数据的正常情况下
		{
			u16RecvLen = stDmaUartPort[u8PortNo].u16RxHead - stDmaUartPort[u8PortNo].u16RxTail;
		}

		if (u16RecvLen > 0 && u16RecvLen < stDmaUartPort[u8PortNo].u16RxBufLen)
		{
			//printf("%d\r\n", u16RecvLen);
			//printf("h = %d, DC = %d, rx = %d\r\n",stDmaUartPort[u8PortNo].u16RxHead, DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream), u16RecvLen);
		}

		for(u16Num = 0; u16Num < u16RecvLen; u16Num++)		// 读取指定长度的数据
		{
			uvIntSave = uniIntDisable();

			// 环形缓冲区已经满了，FIFO从头开始
			if (stDmaUartPort[u8PortNo].u16RxHead < stDmaUartPort[u8PortNo].u16RxTail)	
			{
				// 环形缓冲区满了以后，先从tail读取剩余的数据，再从头开始读数据
				if(stDmaUartPort[u8PortNo].u16RxTail >= stDmaUartPort[u8PortNo].u16RxBufLen)
				{
					stDmaUartPort[u8PortNo].u16RxTail = 0;
				}
			}
			else	// 环形缓冲区还没有满的情况下，tail追head
			{
				if(stDmaUartPort[u8PortNo].u16RxTail == *pu16ReadEnd)	
				{
					uniIntRestore(uvIntSave);
					break;
				}
			}

			// 从环形缓冲区的队尾取出一个字节数据，并更新环形缓冲区队列尾索引
			*(pu8RxData++) = stDmaUartPort[u8PortNo].pu8RxBuf[stDmaUartPort[u8PortNo].u16RxTail++];
			
			uniIntRestore(uvIntSave);
		}
	}

	return u16Num;
}

/***************************************************************************************************
Function: 		DRV_SetDmaTxBuffSize
Description: 	设置发送FIFO大小
Input: 			u8PortNo-->>串口ID号
       			u32TxBuffSize:设置的发送FIFO大小，值不能大于UART_TXBUFF_MAX_SIZE 规定的值
Output: None
Returns: 0:成功；
        -1:u32TxBuffSize大于最大值UART_TXBUFF_MAX_SIZE，或者==0，或者，当前Buffer为空
        -2:UART正在发送中；
        其他:内存申请或释放失败
Others: None
***************************************************************************************************/
static s32 DRV_SetDmaTxBuffSize(u8 u8PortNo, u32 u32TxBuffSize)
{
    UINTPTR    uvIntSave;
    u8 *pu8TxBuf    = stDmaUartPort[u8PortNo].pu8TxBuf;  /* 备份之前申请的pu8TxBuf资源 */
    u8 *pu8TxBufTmp = NULL;

    if ((u32TxBuffSize > UART_TXBUFF_MAX_SIZE) || (0 == u32TxBuffSize) || (NULL == pu8TxBuf))
    {
        ERR_TRACE;
        return DRV_ERR1;   
    }

    /* 设置BUFF大小和当前一致，则直接返回 */
    if (u32TxBuffSize == (u32)(stDmaUartPort[u8PortNo].u16TxBufLen))
    {
        return DRV_OK;
    }

	pu8TxBufTmp = (u8 *)safe_malloc(u32TxBuffSize);
    if (NULL == pu8TxBufTmp)
    {
        ERR_TRACE;
        return DRV_ERR_NO_MEMORY;
    }

    /* 对申请空间初始化 */
	memset(pu8TxBufTmp, 0, u32TxBuffSize);	// FIXME!! - 换成安全函数库

    uvIntSave = uniIntDisable(); 
    stDmaUartPort[u8PortNo].pu8TxBuf     = pu8TxBufTmp;
    stDmaUartPort[u8PortNo].u16TxBufLen  = (u16)u32TxBuffSize;
    stDmaUartPort[u8PortNo].u16TxHead    = 0;
    stDmaUartPort[u8PortNo].u16TxTail    = 0;
	DRV_DmaUartTxInit(u8PortNo, stDmaUartPort[u8PortNo].pu8TxBuf, stDmaUartPort[u8PortNo].u16TxBufLen);
    uniIntRestore(uvIntSave);

    /* 释放之前申请的pu8TxBuf资源 */
	(void)safe_free(pu8TxBuf);
	
    return DRV_OK;
}

/***************************************************************************************************
Function:		DRV_SetDmaRxBuffSize
Description: 	设置接收FIFO大小
Input: 			u8PortNo-->>串口ID号
       			u32RxBuffSize:设置的接收FIFO大小，值不能大于UART_RXBUFF_MAX_SIZE 规定的值
Output: None
Returns: 0:成功；
        -1:u32RxBuffSize大于最大值UART_RXBUFF_MAX_SIZE，或者==0，或者，当前Buffer为空
        -2:UART正在接收数据中；
        其他:内存申请或释放失败
Others: None
***************************************************************************************************/
static s32 DRV_SetDmaRxBuffSize(u8 u8PortNo,u32 u32RxBuffSize)
{
    UINTPTR    uvIntSave;
    u8 *pu8RxBuf    = stDmaUartPort[u8PortNo].pu8RxBuf;  /* 备份之前申请的pu8RxBuf资源 */
    u8 *pu8RxBufTmp = NULL;

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
    if ((u32RxBuffSize > UART_RXBUFF_MAX_SIZE) || (0 == u32RxBuffSize) || (NULL == pu8RxBuf))
    {
        ERR_TRACE;
        return DRV_ERR1;   
    }

    /* 设置BUFF大小和当前一致，则直接返回 */
    if (u32RxBuffSize == (u32)(stDmaUartPort[u8PortNo].u16RxBufLen))
    {
        return DRV_OK;
    }

    /* 申请BUFF空间 */
	pu8RxBufTmp = (u8 *)safe_malloc(u32RxBuffSize);
    if (NULL == pu8RxBufTmp)
    {
        ERR_TRACE;
        return DRV_ERR_NO_MEMORY;
    }

    /* 对申请空间初始化 */
	memset(pu8RxBufTmp, 0, u32RxBuffSize);	// FIXME!! - 换成安全函数库

    uvIntSave = uniIntDisable(); 
    stDmaUartPort[u8PortNo].pu8RxBuf    = pu8RxBufTmp;
    stDmaUartPort[u8PortNo].u16RxBufLen = (u16)u32RxBuffSize;
    stDmaUartPort[u8PortNo].u16RxHead   = 0;
    stDmaUartPort[u8PortNo].u16RxTail   = 0;
	DRV_DmaUartRxInit(u8PortNo, stDmaUartPort[u8PortNo].pu8RxBuf, stDmaUartPort[u8PortNo].u16RxBufLen);
    uniIntRestore(uvIntSave);

    /* 释放之前申请的pu8RxBuf资源 */
    safe_free(pu8RxBuf);

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
    return DRV_OK;
}


/*******************************************************************************
* Function Name 	: DRV_DmaUartCtl
* Description		: 串口DMA设置接收事件
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu32Arg: 接收事件标志传参指针
					  pstEventFlagsGrp: 事件标志组指针
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_DmaUartCtl(u8 u8PortNo, u8 u8Cmd, u32 *pu32Arg, OS_FLAG_GRP *pstEventFlagsGrp)
{
	s32 s32Rtn = 0;
	
    /* 检验参数是否越界，越界返回错误 */
	if (u8PortNo >= UART_PORT_NUM || NULL == pu32Arg)
	{
		ERR_TRACE;
        return DRV_ERR1;
	}
	
	switch(u8Cmd)
	{
    	case SET_UART_DMA_RX_EVENT:
			if (NULL == pstEventFlagsGrp)
			{
				ERR_TRACE;
        		return DRV_ERR2;
			}
			stDmaUartPort[u8PortNo].pstUartRxEventFlagsGrp = pstEventFlagsGrp;
		    stDmaUartPort[u8PortNo].u32RxEventFlag         = *pu32Arg;
		    stDmaUartPort[u8PortNo].u8RxEventEnable 	   = YES;
			break;

		case SET_UART_DMA_TX_BUFF_LEN:
            s32Rtn = DRV_SetDmaTxBuffSize(u8PortNo, *pu32Arg);
            break;
			
        case SET_UART_DMA_RX_BUFF_LEN:
            s32Rtn = DRV_SetDmaRxBuffSize(u8PortNo, *pu32Arg);
            break;
			
		default:
			ERR_TRACE;
			return DRV_ERR3;
	}	

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	return s32Rtn;
}

/*******************************************************************************
* Function Name 	: UsartDma_Interrupt
* Description		: 串口中断(DMA方式)
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void UsartDmaInterrupt(u8 u8PortNo)   
{  
	OS_ERR err;
	u8 u8GrpId = 0;		// 暂时定为0
	USART_TypeDef* USARTx = pstUsart(u8PortNo);

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	#if 0
    // 发送完成中断处理
    if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_TC) != RESET)
    {  
        /* 关闭发送完成中断  */ 
        USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, DISABLE);  
		
        /* 发送完成  */
        // 485接收使能
    }  
	#endif

    // "检测到空闲线路"中断标志位IDLE中断处理，表示总线接收数据完成。
	if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_IDLE) != RESET)
	{
		//DRV_GpioPinWrite(PORTE(1), GPIO_HIGH);
		
		// 1.读入USART_SR寄存器
		USARTx->SR;

		// 2.然后读入USART_DR寄存器,表示对USART_SR寄存器的IDLE中断标志位进行清零
		USARTx->DR;

		// *事件通知的方式, 通知接收任务从环形缓冲区中取走数据
		if(YES == stDmaUartPort[u8PortNo].u8RxEventEnable)  
	    {
			//printf("<%s>-line:%d\r\n\r\n", __FUNCTION__, __LINE__);
			
	        //向事件标志组UartRxEventFlags发送标志
			OSFlagPost((OS_FLAG_GRP *)(stDmaUartPort[u8PortNo].pstUartRxEventFlagsGrp),
					   (OS_FLAGS)stDmaUartPort[u8PortNo].u32RxEventFlag,
					   (OS_OPT	  )OS_OPT_POST_FLAG_SET,
		               (OS_ERR*	  )&err);

	    }
			
		USART_ClearITPendingBit(pstUsart(u8PortNo), USART_IT_IDLE);         //清除IDLE中断标志

		//DRV_GpioPinWrite(PORTE(1), GPIO_LOW);
	}
} 

/*******************************************************************************
* Function Name 	: DMAStream_Interrupt
* Description		: DMA数据流中断
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void DMAStream_Interrupt(u8 u8PortNo)
{
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);
	
	OSIntEnter(); 

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	// TCIF为传输完成的中断事件标志
    if(DMA_GetITStatus(pstDmaCfg->pstDmaStream, g_u32TxDoneIntFlag[u8PortNo][u8GrpId]) != RESET)   
    {  
        /* 清除标志位 */
		DMA_ClearITPendingBit(pstDmaCfg->pstDmaStream, g_u32TxDoneIntFlag[u8PortNo][u8GrpId]);
		
        /* 关闭DMA */
        //DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

		//USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, DISABLE);  //使能串口的DMA发送  
		
        /* 打开发送完成中断,确保最后一个字节发送成功 */
        //USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, ENABLE);  

		//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
    }  
	
	OSIntExit();  
}

#if 1
void DMA2_Stream7_IRQHandler(void)
{
	u8 u8GrpId = 1;		// 暂时定为0

	if (u8GrpId)
	{
		// UART1对应的DMA中断服务函数
		DMAStream_Interrupt(0);
	}
	else
	{
		// UART6对应的DMA中断服务函数
		DMAStream_Interrupt(5);
	}
}
#endif

#if 1
// UART2对应的DMA中断服务函数
void DMA1_Stream6_IRQHandler(void)
{
	DMAStream_Interrupt(1);
}
#endif


// UART3对应的DMA中断服务函数
void DMA1_Stream3_IRQHandler(void)
{
	DMAStream_Interrupt(2);
}

// UART4对应的DMA中断服务函数
void DMA1_Stream4_IRQHandler(void)
{
	DMAStream_Interrupt(3);
}

// UART5对应的DMA中断服务函数
void DMA1_Stream7_IRQHandler(void)
{
	DMAStream_Interrupt(4);
}

// UART6对应的DMA中断服务函数
void DMA2_Stream6_IRQHandler(void)
{
	u8 u8GrpId = 1;		// 暂时定为0

	if (u8GrpId)
	{
		// UART6对应的DMA中断服务函数
		DMAStream_Interrupt(5);
	}
}

#ifdef __cplusplus
}
#endif /* extern "C" */


