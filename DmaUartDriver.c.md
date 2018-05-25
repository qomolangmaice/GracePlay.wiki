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

#include "DevId.h"
#include "Private.h"
#include "DriverConfig.h"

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
	
    u8  *pu8RxBuf;							/* 接收环形缓冲区	   	*/
    u16  u16RxBufLen;						/* 接收环形缓冲区长度	*/
    u16  u16RxHead;							/* 接收环形缓冲区头索引	*/
    u16  u16RxTail;							/* 接收环形缓冲区尾索引	*/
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
* Function Name 	: DRV_InitUartInfo
* Description		: 初始化串口全局控制信息
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_InitDmaUartInfo(u8 u8PortNo)
{
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	if (NULL == pstUartCfg)
	{
		ERR_TRACE;
		return ;
	}

	stDmaUartPort[u8PortNo].pstUartRxEventFlagsGrp = NULL;
    stDmaUartPort[u8PortNo].u32RxEventFlag = 0x0;
    stDmaUartPort[u8PortNo].u8RxEventEnable = NO;
	stDmaUartPort[u8PortNo].pu8RxBuf = pstUartCfg->pu8DmaRxBuf;
	stDmaUartPort[u8PortNo].u16RxBufLen = pstUartCfg->u16DmaRxLen;
	memset(stDmaUartPort[u8PortNo].pu8RxBuf, 0, stDmaUartPort[u8PortNo].u16RxBufLen);		// FIXME!! - 换成安全函数库
	stDmaUartPort[u8PortNo].u16RxHead    = 0;
    stDmaUartPort[u8PortNo].u16RxTail    = 0;
}

/*******************************************************************************
* Function Name 	: DRV_DmaInit
* Description		: DMA初始化
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pstDmaCfg: 发送数据长度
					  pu8Buf: DMA缓冲区指针
					  u32DmaBufSize: DMA缓冲区大小
					  u32Direct: DMA方向
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_DmaInit(u8 u8PortNo, DMA_CFG_ST *pstDmaCfg, u8 *pu8Buf, u32 u32DmaBufSize, u32 u32Direct)
{
	DMA_InitTypeDef  DMA_InitStructure;
	
	USART_TypeDef* USARTx = pstUsart(u8PortNo);

	u32 tmpreg = 0;

	if ((NULL == pstDmaCfg) || (NULL == pu8Buf))
	{
		return DRV_ERR1;
	}

	if (u8PortNo > 6)
	{
		return DRV_ERR2;
	}

	#if 0

	/* 配置 DMA Stream */
	DMA_InitStructure.DMA_Channel 				= pstDmaCfg->u32DmaCh;  							// 通道选择
 	DMA_InitStructure.DMA_PeripheralBaseAddr 	= (u32)(&(USARTx->DR));								// DMA外设地址
 	DMA_InitStructure.DMA_Memory0BaseAddr 		= (u32)pu8Buf;										// DMA 接收数据原地址
 	DMA_InitStructure.DMA_DIR 					= u32Direct;										// 外设到存储器模式
 	DMA_InitStructure.DMA_BufferSize 			= u32DmaBufSize;									// 数据传输量 
 	DMA_InitStructure.DMA_PeripheralInc 		= DMA_PeripheralInc_Disable;						// 外设非增量模式
 	DMA_InitStructure.DMA_MemoryInc 			= DMA_MemoryInc_Enable;								// 存储器增量模式
 	DMA_InitStructure.DMA_PeripheralDataSize 	= DMA_PeripheralDataSize_Byte;						// 外设数据长度:8位
 	DMA_InitStructure.DMA_MemoryDataSize 		= DMA_MemoryDataSize_Byte;							// 存储器数据长度:8位
 	DMA_InitStructure.DMA_Mode 					= DMA_Mode_Normal;									// 使用普通模式 
 	DMA_InitStructure.DMA_Priority 				= DMA_Priority_High;								// 高优先级
 	DMA_InitStructure.DMA_FIFOMode 				= DMA_FIFOMode_Disable;         
 	DMA_InitStructure.DMA_FIFOThreshold 		= DMA_FIFOThreshold_HalfFull;
 	DMA_InitStructure.DMA_MemoryBurst 			= DMA_MemoryBurst_Single;							// 存储器突发单次传输
 	DMA_InitStructure.DMA_PeripheralBurst 		= DMA_PeripheralBurst_Single;						// 外设突发单次传输
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);	// 初始化DMA Stream
	
	#else

	/* Disable the selected DMAy Streamx */
	pstDmaCfg->pstDmaStream->CR &= ~((u32)DMA_SxCR_EN);

	/* Reset DMAy Streamx control register */
	pstDmaCfg->pstDmaStream->CR  = 0;

	/* Reset DMAy Streamx Number of Data to Transfer register */
	pstDmaCfg->pstDmaStream->NDTR = 0;

	/* Reset DMAy Streamx peripheral address register */
	pstDmaCfg->pstDmaStream->PAR  = 0;

	/* Reset DMAy Streamx memory 0 address register */
	pstDmaCfg->pstDmaStream->M0AR = 0;

	/* Reset DMAy Streamx memory 1 address register */
	pstDmaCfg->pstDmaStream->M1AR = 0;

	/* Reset DMAy Streamx FIFO control register */
	pstDmaCfg->pstDmaStream->FCR = (u32)0x00000021; 

	/* Reset interrupt pending bits for the selected stream */
	if (pstDmaCfg->pstDmaStream == DMA1_Stream0)
	{
		/* Reset interrupt pending bits for DMA1 Stream0 */
		DMA1->LIFCR = DMA_Stream0_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream1)
	{
		/* Reset interrupt pending bits for DMA1 Stream1 */
		DMA1->LIFCR = DMA_Stream1_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream2)
	{
		/* Reset interrupt pending bits for DMA1 Stream2 */
		DMA1->LIFCR = DMA_Stream2_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream3)
	{
		/* Reset interrupt pending bits for DMA1 Stream3 */
		DMA1->LIFCR = DMA_Stream3_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream4)
	{
		/* Reset interrupt pending bits for DMA1 Stream4 */
		DMA1->HIFCR = DMA_Stream4_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream5)
	{
		/* Reset interrupt pending bits for DMA1 Stream5 */
		DMA1->HIFCR = DMA_Stream5_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream6)
	{
		/* Reset interrupt pending bits for DMA1 Stream6 */
		DMA1->HIFCR = (uint32_t)DMA_Stream6_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA1_Stream7)
	{
		/* Reset interrupt pending bits for DMA1 Stream7 */
		DMA1->HIFCR = DMA_Stream7_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream0)
	{
		/* Reset interrupt pending bits for DMA2 Stream0 */
		DMA2->LIFCR = DMA_Stream0_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream1)
	{
		/* Reset interrupt pending bits for DMA2 Stream1 */
		DMA2->LIFCR = DMA_Stream1_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream2)
	{
		/* Reset interrupt pending bits for DMA2 Stream2 */
		DMA2->LIFCR = DMA_Stream2_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream3)
	{
		/* Reset interrupt pending bits for DMA2 Stream3 */
		DMA2->LIFCR = DMA_Stream3_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream4)
	{
		/* Reset interrupt pending bits for DMA2 Stream4 */
		DMA2->HIFCR = DMA_Stream4_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream5)
	{
		/* Reset interrupt pending bits for DMA2 Stream5 */
		DMA2->HIFCR = DMA_Stream5_IT_MASK;
	}
	else if (pstDmaCfg->pstDmaStream == DMA2_Stream6)
	{
		/* Reset interrupt pending bits for DMA2 Stream6 */
		DMA2->HIFCR = DMA_Stream6_IT_MASK;
	}
	else 
	{
		if (pstDmaCfg->pstDmaStream == DMA2_Stream7)
		{
			/* Reset interrupt pending bits for DMA2 Stream7 */
			DMA2->HIFCR = DMA_Stream7_IT_MASK;
		}
	}

	/*------------------------- DMAy Streamx CR Configuration ------------------*/
	/* Get the pstDmaCfg->pstDmaStream CR value */
	tmpreg = pstDmaCfg->pstDmaStream->CR;

	/* Clear CHSEL, MBURST, PBURST, PL, MSIZE, PSIZE, MINC, PINC, CIRC and DIR bits */
	tmpreg &= ((u32)~(DMA_SxCR_CHSEL | DMA_SxCR_MBURST | DMA_SxCR_PBURST | \
	                     DMA_SxCR_PL | DMA_SxCR_MSIZE | DMA_SxCR_PSIZE | \
	                     DMA_SxCR_MINC | DMA_SxCR_PINC | DMA_SxCR_CIRC | \
	                     DMA_SxCR_DIR));

	/* Configure DMAy Streamx: */
	/* Set CHSEL bits according to DMA_CHSEL value */
	/* Set DIR bits according to DMA_DIR value */
	/* Set PINC bit according to DMA_PeripheralInc value */
	/* Set MINC bit according to DMA_MemoryInc value */
	/* Set PSIZE bits according to DMA_PeripheralDataSize value */
	/* Set MSIZE bits according to DMA_MemoryDataSize value */
	/* Set CIRC bit according to DMA_Mode value */
	/* Set PL bits according to DMA_Priority value */
	/* Set MBURST bits according to DMA_MemoryBurst value */
	/* Set PBURST bits according to DMA_PeripheralBurst value */

	tmpreg |= pstDmaCfg->u32DmaCh | u32Direct |
	        DMA_PeripheralInc_Disable | DMA_MemoryInc_Enable |
	        DMA_PeripheralDataSize_Byte | DMA_MemoryDataSize_Byte |
	        DMA_Mode_Normal | DMA_Priority_High |
	        DMA_FIFOMode_Disable | DMA_PeripheralBurst_Single;
	
	/* Write to DMAy Streamx CR register */
	pstDmaCfg->pstDmaStream->CR = tmpreg;

	/*------------------------- DMAy Streamx FCR Configuration -----------------*/
	/* Get the pstDmaCfg->pstDmaStream FCR value */
	tmpreg = pstDmaCfg->pstDmaStream->FCR;

	/* Clear DMDIS and FTH bits */
	tmpreg &= (u32)~(DMA_SxFCR_DMDIS | DMA_SxFCR_FTH);

	/* Configure DMAy Streamx FIFO: 
	Set DMDIS bits according to DMA_FIFOMode value 
	Set FTH bits according to DMA_FIFOThreshold value */
	tmpreg |= DMA_FIFOMode_Disable | DMA_FIFOThreshold_HalfFull;

	/* Write to DMAy Streamx CR */
	pstDmaCfg->pstDmaStream->FCR = tmpreg;

	/*------------------------- DMAy Streamx NDTR Configuration ----------------*/
	/* Write to DMAy Streamx NDTR register */
	pstDmaCfg->pstDmaStream->NDTR = u32DmaBufSize;

	/*------------------------- DMAy Streamx PAR Configuration -----------------*/
	/* Write to DMAy Streamx PAR */
	pstDmaCfg->pstDmaStream->PAR = (u32)(&(USARTx->DR));

	/*------------------------- DMAy Streamx M0AR Configuration ----------------*/
	/* Write to DMAy Streamx M0AR */
	pstDmaCfg->pstDmaStream->M0AR = (u32)pu8Buf;

	#endif
	
	return DRV_OK;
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
	
	//DMA_DeInit(pstDmaCfg->pstDmaStream);
	
	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	// 等待DMA可配置 

	#if 0
	/* 配置 DMA Stream */
	DMA_InitStructure.DMA_Channel 				= pstDmaCfg->u32DmaCh;  							// 通道选择
 	DMA_InitStructure.DMA_PeripheralBaseAddr 	= (u32)(&(USARTx->DR));								// DMA外设地址
 	DMA_InitStructure.DMA_Memory0BaseAddr 		= (u32)pu8RxBuf;									// DMA 接收数据原地址
 	DMA_InitStructure.DMA_DIR 					= DMA_DIR_PeripheralToMemory;						// 外设到存储器模式
 	DMA_InitStructure.DMA_BufferSize 			= u32DmaBufSize;									// 数据传输量 
 	DMA_InitStructure.DMA_PeripheralInc 		= DMA_PeripheralInc_Disable;						// 外设非增量模式
 	DMA_InitStructure.DMA_MemoryInc 			= DMA_MemoryInc_Enable;								// 存储器增量模式
 	DMA_InitStructure.DMA_PeripheralDataSize 	= DMA_PeripheralDataSize_Byte;						// 外设数据长度:8位
 	DMA_InitStructure.DMA_MemoryDataSize 		= DMA_MemoryDataSize_Byte;							// 存储器数据长度:8位
 	DMA_InitStructure.DMA_Mode 					= DMA_Mode_Normal;									// 使用普通模式 
 	DMA_InitStructure.DMA_Priority 				= DMA_Priority_High;								// 高优先级
 	DMA_InitStructure.DMA_FIFOMode 				= DMA_FIFOMode_Disable;         					// FIFO模式
 	DMA_InitStructure.DMA_FIFOThreshold 		= DMA_FIFOThreshold_HalfFull;						// FIFO为满
 	DMA_InitStructure.DMA_MemoryBurst 			= DMA_MemoryBurst_Single;							// 存储器突发单次传输
 	DMA_InitStructure.DMA_PeripheralBurst 		= DMA_PeripheralBurst_Single;						// 外设突发单次传输
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);	// 初始化DMA Stream
	#else
	/* 配置 DMA Stream */
	DMA_InitStructure.DMA_Channel				= pstDmaCfg->u32DmaCh;								// 通道选择
	DMA_InitStructure.DMA_PeripheralBaseAddr	= (u32)(&(USARTx->DR)); 							// DMA外设地址
	DMA_InitStructure.DMA_Memory0BaseAddr		= (u32)pu8RxBuf;									// DMA 接收数据原地址
	DMA_InitStructure.DMA_DIR					= DMA_DIR_PeripheralToMemory;						// 外设到存储器模式
	DMA_InitStructure.DMA_BufferSize			= u32DmaBufSize;									// 数据传输量 
	DMA_InitStructure.DMA_PeripheralInc 		= DMA_PeripheralInc_Disable;						// 外设非增量模式
	DMA_InitStructure.DMA_MemoryInc 			= DMA_MemoryInc_Enable; 							// 存储器增量模式
	DMA_InitStructure.DMA_PeripheralDataSize	= DMA_PeripheralDataSize_Byte;						// 外设数据长度:8位
	DMA_InitStructure.DMA_MemoryDataSize		= DMA_MemoryDataSize_Byte;							// 存储器数据长度:8位
	DMA_InitStructure.DMA_Mode					= DMA_Mode_Circular;								// 使用循环模式 
	DMA_InitStructure.DMA_Priority				= DMA_Priority_High;								// 高优先级
	DMA_InitStructure.DMA_FIFOMode				= DMA_FIFOMode_Disable;								// FIFO模式
	DMA_InitStructure.DMA_FIFOThreshold 		= DMA_FIFOThreshold_1QuarterFull;					// FIFO阈值设置为1/4的FIFO_SIZE大小，即4字节
	DMA_InitStructure.DMA_MemoryBurst			= DMA_MemoryBurst_Single;							// 存储器突发单次传输
	DMA_InitStructure.DMA_PeripheralBurst		= DMA_PeripheralBurst_Single;						// 外设突发单次传输
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);	// 初始化DMA Stream
	#endif

	if (au8RxFirstRunFlag[u8PortNo] == 0)
	{
		au8RxFirstRunFlag[u8PortNo] = 1;

		//使能串口的DMA接收
		USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Rx,ENABLE);  

		DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE); 
		
		DRV_InitDmaUartInfo(u8PortNo);
		//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	}

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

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

	static u8 au8TxFirstRunFlag[UART_PORT_NUM] = 0;

	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);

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

    DMA_InitStructure.DMA_Channel             = pstDmaCfg->u32DmaCh;              					// 配置DMA通道
    DMA_InitStructure.DMA_PeripheralBaseAddr  = (u32)(&(USARTx->DR));								// DMA外设地址
    DMA_InitStructure.DMA_Memory0BaseAddr     = (u32)pu8TxBuf;             							// DMA 发送数据源地址
    DMA_InitStructure.DMA_DIR                 = DMA_DIR_MemoryToPeripheral;    						// 存储器到外设模式
    DMA_InitStructure.DMA_BufferSize          = u32DmaBufSize;                    					// 长度                  
    DMA_InitStructure.DMA_PeripheralInc       = DMA_PeripheralInc_Disable;    						// 外设地址是否自增
    DMA_InitStructure.DMA_MemoryInc           = DMA_MemoryInc_Enable;         						// 内存地址是否自增
    DMA_InitStructure.DMA_PeripheralDataSize  = DMA_PeripheralDataSize_Byte;      					// 目的数据带宽
    DMA_InitStructure.DMA_MemoryDataSize      = DMA_MemoryDataSize_Byte;      						// 源数据宽度
    DMA_InitStructure.DMA_Mode                = DMA_Mode_Normal;              						// 单次传输模式/循环传输模式
    DMA_InitStructure.DMA_Priority            = DMA_Priority_Medium;             					// DMA优先级
    DMA_InitStructure.DMA_FIFOMode            = DMA_FIFOMode_Disable;          						// FIFO模式/直接模式
    DMA_InitStructure.DMA_FIFOThreshold       = DMA_FIFOThreshold_Full; 							// FIFO大小
    DMA_InitStructure.DMA_MemoryBurst         = DMA_MemoryBurst_Single;       						// 单次传输
    DMA_InitStructure.DMA_PeripheralBurst     = DMA_PeripheralBurst_Single;
	/* 3. 配置DMA */
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);
	
	if (au8TxFirstRunFlag[u8PortNo] == 0)
	{
		au8TxFirstRunFlag[u8PortNo] = 1;

		/* 6. 创建DMA发送中断，配置DMA中断优先级 */
		CreateInterrupt(g_u8DMAStream_IRQChannel[u8PortNo][u8GrpId], 0, 0, 2);

		/* 4.使能DMA中断 */
	    DMA_ITConfig(pstDmaCfg->pstDmaStream, DMA_IT_TC, ENABLE);

		/* 5.使能串口的DMA发送接口 */
	    USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, ENABLE);

		/* 7.初始化默认开启DMA */                  
    	//DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);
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
s32 DRV_DmaUartTx(u8 u8PortNo, u8 *pu8TxBuf, u16 u16TxLen) 
{
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);

	if ((NULL == pstDmaCfg) || (NULL == pu8TxBuf) || (u8PortNo > 6))
	{
		return DRV_ERR1;
	}

	//printf("CurrDataCounter: %d\r\n", DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream));
	while(DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream))
	{
		API_OSTimeDly(1);
	}

	// 禁用DMA
	DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

	// 重新初始化DMA发送
	DRV_DmaUartTxInit(u8PortNo, pu8TxBuf, u16TxLen);

	//使能串口的DMA发送  
	USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, ENABLE);  

	//开始一次DMA传输！
	DRV_DmaUartTxEnable(u8PortNo, u16TxLen); 		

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

	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);

    pu8RxData = pu8RxBuf;

	pu16ReadEnd = &stDmaUartPort[u8PortNo].u16RxHead;

	#if 0
	printf("u16RxHead = %d\r\n", stDmaUartPort[u8PortNo].u16RxHead);
	printf("u16RxTail = %d\r\n", stDmaUartPort[u8PortNo].u16RxTail);
	#endif

	uniIntRestore(uvIntSave);

	#if 0
	for(u16Num = 0; u16Num < u16RxLen; u16Num++)		/*读取指定长度的数据*/
	{
		uvIntSave = uniIntDisable(); 
		if((*pu16ReadEnd == 0) || (stDmaUartPort[u8PortNo].u16RxTail == *pu16ReadEnd))/*接收FIFO中没有数据，则结束数据读取*/
		{
			uniIntRestore(uvIntSave);
			break;
		}

		*(pu8RxData++) = stDmaUartPort[u8PortNo].pu8RxBuf[stDmaUartPort[u8PortNo].u16RxTail++];
		if(stDmaUartPort[u8PortNo].u16RxTail >= stDmaUartPort[u8PortNo].u16RxBufLen) /*接收FIFO发送指针指到FIFO末尾则将指针指向FIFO头*/
		{
			stDmaUartPort[u8PortNo].u16RxTail = 0;
		}
		uniIntRestore(uvIntSave);
	}
	#else

	// 获取当前串口的DMA接收的数据长度
	u16RecvLen = (UART_DMA_BUF_SIZE - stDmaUartPort[u8PortNo].u16RxHead) - DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream);

	// 修改DMA环形缓冲区的数组头索引
	stDmaUartPort[u8PortNo].u16RxHead += u16RecvLen;
	if (u16RecvLen > 0 && u16RecvLen < UART_DMA_BUF_SIZE)
	{
		printf("h = %d, DC = %d, rx = %d\r\n",stDmaUartPort[u8PortNo].u16RxHead, DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream), u16RecvLen);
	}

	// 判断当前DMA环形缓冲区的数组头索引 + 串口DMA缓冲区保留大小是否大于缓冲区最大长度;
	// 如果大于, 则将DMA环形缓冲区的数组头索引从尾部(UART_DMA_BUF_SIZE - UART_DMA_RESERVED_SIZE)修改到DMA环形缓冲区的头部，即起始地址0,
	// 并且将DMA环形缓冲区的数组尾索引同时改到起始地址0.
    //if (stDmaUartPort[u8PortNo].u16RxHead + UART_DMA_RESERVED_SIZE >= stDmaUartPort[u8PortNo].u16RxBufLen)
	if (stDmaUartPort[u8PortNo].u16RxHead >= stDmaUartPort[u8PortNo].u16RxBufLen)
    {
		// 重置DMA_SxCR寄存器的EN bit位禁用DMA数据流传输来刷新FIFO中剩余的数据
		pstDmaCfg->pstDmaStream->CR &= ~((u32)DMA_SxCR_EN);
        stDmaUartPort[u8PortNo].u16RxHead = 0;
    }

	for(u16Num = 0; u16Num < u16RecvLen; u16Num++)		/*读取指定长度的数据*/
	{
		uvIntSave = uniIntDisable(); 
		if((*pu16ReadEnd == 0) || (stDmaUartPort[u8PortNo].u16RxTail == *pu16ReadEnd))/*接收FIFO中没有数据，则结束数据读取*/
		{
			uniIntRestore(uvIntSave);
			break;
		}
		*(pu8RxData++) = stDmaUartPort[u8PortNo].pu8RxBuf[stDmaUartPort[u8PortNo].u16RxTail++];
		//printf("%X ", stDmaUartPort[u8PortNo].pu8RxBuf[stDmaUartPort[u8PortNo].u16RxTail++]);
		if(stDmaUartPort[u8PortNo].u16RxTail >= stDmaUartPort[u8PortNo].u16RxBufLen) /*接收FIFO发送指针指到FIFO末尾则将指针指向FIFO头*/
		{
			stDmaUartPort[u8PortNo].u16RxTail = 0;
		}
		uniIntRestore(uvIntSave);
	}

	#endif

	return u16Num;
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
s32 DRV_DmaUartCtl(u8 u8PortNo, u32 *pu32Arg, OS_FLAG_GRP *pstEventFlagsGrp)
{
    /* 检验参数是否越界，越界返回错误 */
	if (u8PortNo >= UART_PORT_NUM || NULL == pu32Arg || NULL == pstEventFlagsGrp)
	{
		ERR_TRACE;
        return DRV_ERR1;
	}

    stDmaUartPort[u8PortNo].pstUartRxEventFlagsGrp = pstEventFlagsGrp;
    stDmaUartPort[u8PortNo].u32RxEventFlag         = *pu32Arg;
    stDmaUartPort[u8PortNo].u8RxEventEnable 	   = YES;

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	return DRV_OK;
}

void DRV_DmaUartRecv(u8 u8PortNo)
{
	OS_ERR err;
	u16 u16RecvLen = 0;
	u32 i = 0;
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);

	#if 1
	DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);
	#endif

	// 获取当前串口的DMA接收的数据长度
	u16RecvLen = (UART_DMA_BUF_SIZE - stDmaUartPort[u8PortNo].u16RxHead) - DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream);

	// 修改DMA环形缓冲区的数组头索引
	stDmaUartPort[u8PortNo].u16RxHead += u16RecvLen;
	if (u16RecvLen > 0 && u16RecvLen < UART_DMA_BUF_SIZE)
	{
		//printf("h = %d, DC = %d, rx = %d\r\n",stDmaUartPort[u8PortNo].u16RxHead, DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream), u16RecvLen);
	}

	// 判断当前DMA环形缓冲区的数组头索引 + 串口DMA缓冲区保留大小是否大于缓冲区最大长度;
	// 如果大于, 则将DMA环形缓冲区的数组头索引从尾部(UART_DMA_BUF_SIZE - UART_DMA_RESERVED_SIZE)修改到DMA环形缓冲区的头部，即起始地址0,
	// 并且将DMA环形缓冲区的数组尾索引同时改到起始地址0.
    //if (stDmaUartPort[u8PortNo].u16RxHead + UART_DMA_RESERVED_SIZE >= stDmaUartPort[u8PortNo].u16RxBufLen)
	if (stDmaUartPort[u8PortNo].u16RxHead >= stDmaUartPort[u8PortNo].u16RxBufLen)
    {
        stDmaUartPort[u8PortNo].u16RxHead = 0;
		//stDmaUartPort[u8PortNo].u16RxTail = 0;
    }
	
	#if 1
	// *事件通知的方式, 通知接收任务从环形缓冲区中取走数据
	if((YES == stDmaUartPort[u8PortNo].u8RxEventEnable) && (stDmaUartPort[u8PortNo].u16RxHead != 0))  
    {
		//printf("<%s>-line:%d\r\n\r\n", __FUNCTION__, __LINE__);
		
        //向事件标志组UartRxEventFlags发送标志
		OSFlagPost((OS_FLAG_GRP *)(stDmaUartPort[u8PortNo].pstUartRxEventFlagsGrp),
				   (OS_FLAGS)stDmaUartPort[u8PortNo].u32RxEventFlag,
				   (OS_OPT	  )OS_OPT_POST_FLAG_SET,
	               (OS_ERR*	  )&err);

    }
	#endif

	// 重新设置下一次串口DMA的缓冲区接收地址和接收缓冲区大小
	#if 1
	
	//DRV_DmaUartRxInit(u8PortNo, &stDmaUartPort[u8PortNo].pu8RxBuf[stDmaUartPort[u8PortNo].u16RxHead], (UART_DMA_BUF_SIZE - stDmaUartPort[u8PortNo].u16RxHead));

	//DMA_DeInit(pstDmaCfg->pstDmaStream);
	
	DRV_DmaInit(u8PortNo, 
				pstDmaCfg, 
				&stDmaUartPort[u8PortNo].pu8RxBuf[stDmaUartPort[u8PortNo].u16RxHead], 
				(UART_DMA_BUF_SIZE - stDmaUartPort[u8PortNo].u16RxHead), 
				DMA_DIR_PeripheralToMemory);
		
	DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);	
	
	#endif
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
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);
	USART_TypeDef* USARTx = pstUsart(u8PortNo);

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	
    // 发送完成中断处理
    if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_TC) != RESET)
    {  
        /* 关闭发送完成中断  */ 
        USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, DISABLE);  
		
        /* 发送完成  */
        // 485接收使能
    }  

	#if 1
    // "检测到空闲线路"中断标志位IDLE中断处理，表示总线接收数据完成。
	if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_IDLE) != RESET)
	{
		// 1.读入USART_SR寄存器
		USARTx->SR;

		// 2.然后读入USART_DR寄存器,表示对USART_SR寄存器的IDLE中断标志位进行清零
		USARTx->DR;

		DRV_DmaUartRecv(u8PortNo);
		
		USART_ClearITPendingBit(pstUsart(u8PortNo), USART_IT_IDLE);         //清除IDLE中断标志
	}
	#endif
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

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	// TCIF为传输完成的中断事件标志
    if(DMA_GetITStatus(pstDmaCfg->pstDmaStream, g_u32TxDoneIntFlag[u8PortNo][u8GrpId]) != RESET)   
    {  
        /* 清除标志位 */
		DMA_ClearITPendingBit(pstDmaCfg->pstDmaStream, g_u32TxDoneIntFlag[u8PortNo][u8GrpId]);
		
        /* 关闭DMA */
        DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

		USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, DISABLE);  //使能串口的DMA发送  
		
        /* 打开发送完成中断,确保最后一个字节发送成功 */
        USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, ENABLE);  

		printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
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


