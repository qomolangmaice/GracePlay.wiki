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
#include "UartDriver.h"
#include "SysCfgDriver.h"
#include "DriverConfig.h"
#include "RccBusPeriphDriver.h"

#include "board.h"

#include "stm32f4xx.h"
#include "stm32f4xx_dma.h"
#include "stm32f4xx_usart.h"

#define		TX_BUF_LEN			256
#define		RX_BUF_LEN			256
#define 	DMA_RECV_BUFSIZE 	(6 * 1024)
#define 	DMA_RECV_INTERV   	400

u16 g_u16DmaBufTail = 0;
u16 g_u16DmaBufRxHead = 0;
u16 g_u16DmaBufRxEnd = 0;
u8  g_u8DmaRxBuf[DMA_RECV_BUFSIZE];

/*********************** UART寄存器 ***********************/
typedef struct
{
  volatile u32   USART_SR;         /*!< USART Status register,                   Address offset: 0x00 */
  volatile u32   USART_DR;         /*!< USART Data register,                     Address offset: 0x04 */
  volatile u32   USART_BRR;        /*!< USART Baud rate register,                Address offset: 0x08 */ 
  volatile u32   USART_CR1;        /*!< USART Control register 1,                Address offset: 0x0C */
  volatile u32   USART_CR2;        /*!< USART Control register 2,                Address offset: 0x10 */                                            
  volatile u32   USART_CR3;        /*!< USART Control register 3,                Address offset: 0x14 */                                               
  volatile u32   USART_GTPR;       /*!< USART Guard time and prescaler register, Address offset: 0x18 */
} USART_REGS;

static const u32 USART_BASE_REG[UART_PORT_NUM] = {USART1_BASE, USART2_BASE, USART3_BASE, UART4_BASE, UART5_BASE, USART6_BASE};

// 基于STM32的UART库对串口的序号抽象接口
#define pstUsart(PortNo)           ((USART_TypeDef *)(USART_BASE_REG[PortNo]))

// 基于寄存器对串口的序号抽象接口
#define pstUsartRegCfg(PortNo)      ((USART_REGS *)(USART_BASE_REG[PortNo]))

typedef struct
{
	DMA_Stream_TypeDef *pstDmaStream;		// DMA数据流
	u32 u32DmaCh;							// DMA通道
} DMA_CFG_ST;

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
/* USART6 */ {{DMA2_Stream7, DMA_Channel_5}, {DMA2_Stream7,	DMA_Channel_5}},
};

// DMA发送完成中断标志位
static const u32 g_u32TxDoneIntFlag[UART_PORT_NUM] = {DMA_IT_TCIF7, DMA_IT_TCIF6, DMA_IT_TCIF3, DMA_IT_TCIF4, DMA_IT_TCIF7, DMA_IT_TCIF7};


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
	
	DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);						//关闭DMA传输 
	
	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	//确保DMA可以被设置	
		
	DMA_SetCurrDataCounter(pstDmaCfg->pstDmaStream, u16TxLen);		//数据传输量  
 
	DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);					    //开启DMA传输   

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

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

	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);

	if ((NULL == pstDmaCfg) || (NULL == pu8RxBuf))
	{
		return DRV_ERR1;
	}

	if (u8PortNo > 6)
	{
		return DRV_ERR1;
	}
	
	if((u32)pstDmaCfg->pstDmaStream > (u32)DMA2)// 得到当前stream是属于DMA2还是DMA1
	{
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA2, ENABLE);	// DMA2时钟使能 
	}
	else 
	{
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA1, ENABLE);	// DMA1时钟使能 
	}
	
	DMA_DeInit(pstDmaCfg->pstDmaStream);
	
	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	// 等待DMA可配置 
	
	/* 配置 DMA Stream */
	DMA_InitStructure.DMA_Channel 				= pstDmaCfg->u32DmaCh;  							// 通道选择
 	DMA_InitStructure.DMA_PeripheralBaseAddr 	= (u32)(&(pstUsartRegCfg(u8PortNo)->USART_DR));		// DMA外设地址
 	DMA_InitStructure.DMA_Memory0BaseAddr 		= (u32)pu8RxBuf;										// DMA 接收数据原地址
 	DMA_InitStructure.DMA_DIR 					= DMA_DIR_PeripheralToMemory;						// 外设到存储器模式
 	DMA_InitStructure.DMA_BufferSize 			= u32DmaBufSize;									// 数据传输量 
 	DMA_InitStructure.DMA_PeripheralInc 		= DMA_PeripheralInc_Disable;						// 外设非增量模式
 	DMA_InitStructure.DMA_MemoryInc 			= DMA_MemoryInc_Enable;								// 存储器增量模式
 	DMA_InitStructure.DMA_PeripheralDataSize 	= DMA_PeripheralDataSize_Byte;						// 外设数据长度:8位
 	DMA_InitStructure.DMA_MemoryDataSize 		= DMA_MemoryDataSize_Byte;							// 存储器数据长度:8位
 	DMA_InitStructure.DMA_Mode 					= DMA_Mode_Normal;									//  使用普通模式 
 	DMA_InitStructure.DMA_Priority 				= DMA_Priority_High;								// 中等优先级
 	DMA_InitStructure.DMA_FIFOMode 				= DMA_FIFOMode_Disable;         
 	DMA_InitStructure.DMA_FIFOThreshold 		= DMA_FIFOThreshold_HalfFull;
 	DMA_InitStructure.DMA_MemoryBurst 			= DMA_MemoryBurst_Single;							// 存储器突发单次传输
 	DMA_InitStructure.DMA_PeripheralBurst 		= DMA_PeripheralBurst_Single;						// 外设突发单次传输
	DMA_Init(pstDmaCfg->pstDmaStream, &DMA_InitStructure);	// 初始化DMA Stream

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

	static u8 u8FirstRunFlag = 0;

	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);

	/* 定义串口中断通道数组(存放各个串口中断源) */
	u8 DMAStream_IRQChannel[UART_PORT_NUM]
		= {DMA2_Stream7_IRQn, DMA1_Stream6_IRQn, DMA1_Stream3_IRQn,
	   	   DMA1_Stream4_IRQn, DMA1_Stream7_IRQn, DMA2_Stream7_IRQn};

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
		printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA2, ENABLE);	// DMA2时钟使能 
	}
	else 
	{
		printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
		RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_DMA1, ENABLE);	// DMA1时钟使能 
	}
	
	DMA_DeInit(pstDmaCfg->pstDmaStream);

	while (DMA_GetCmdStatus(pstDmaCfg->pstDmaStream) != DISABLE);	//等待DMA可配置 

    DMA_InitStructure.DMA_Channel             = pstDmaCfg->u32DmaCh;              					// 配置DMA通道
    DMA_InitStructure.DMA_PeripheralBaseAddr  = (u32)(&(pstUsartRegCfg(u8PortNo)->USART_DR));		// DMA外设地址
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

	#if 0
	if (u8FirstRunFlag == 0)
	{
		u8FirstRunFlag = 1;

		/* 6. 创建DMA发送中断，配置DMA中断优先级 */
		CreateInterrupt(DMAStream_IRQChannel[u8PortNo], 0, 0, 2);

		/* 4.使能DMA中断 */
	    DMA_ITConfig(pstDmaCfg->pstDmaStream, DMA_IT_TC, ENABLE);

		/* 5.使能串口的DMA发送接口 */
	    USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, ENABLE);
	}
	#endif

    /* 7.初始化默认禁用DMA */                  
    //DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

	/* 7.初始化默认开启DMA */                  
    //DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);

	printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_DmaUartTx
* Description		: 串口DMA方式发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
					  pu32RxBuf: 接收缓冲区指针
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

	printf("CurrDataCounter: %d\r\n", DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream));
	while(DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream))
	{
		API_OSTimeDly(1);
	}

	DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

	#if 1
	//HwdqDMAMTPConfig(DMA2_Stream7,DMA_Channel_5,(u32)&USART6->DR,(u32)p,n);//DMA2,STEAM7,CH4,外设为串口1,存储器为SendBuff,长度为:SEND_BUF_SIZE.
	DRV_DmaUartTxInit(u8PortNo, pu8TxBuf, u16TxLen);
	#endif

	printf("pu8TxDataTmp: %s\r\n", pu8TxBuf);
	
	USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, ENABLE);  //使能串口的DMA发送  

	DRV_DmaUartTxEnable(u8PortNo, u16TxLen); 		//开始一次DMA传输！

	printf("<%s>-line:%d\r\n\r\n", __FUNCTION__, __LINE__);

	return DRV_OK;
}

void UsartDma_Interrupt(u8 u8PortNo)   
{  
	u16 len;
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartRxDmaCfg[u8PortNo][u8GrpId]);
	
	OSIntEnter(); 
	
    /* 发送完成中断处理 */
    if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_TC) == RESET)
    {  
        /* 关闭发送完成中断  */ 
        USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, DISABLE);  
		
        /* 发送完成  */
        // 485接收使能
    }  
	
    /* 接收完成中断处理 */
	if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_IDLE) != RESET)
	{
		//USART6->SR;
		//USART6->DR;
		
		pstUsartRegCfg(u8PortNo)->USART_SR;
		pstUsartRegCfg(u8PortNo)->USART_DR;
		
		DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);
		
		len = (DMA_RECV_BUFSIZE - g_u16DmaBufRxEnd) - DMA_GetCurrDataCounter(pstDmaCfg->pstDmaStream);
		g_u16DmaBufRxEnd += len;
		//gUartRecvSizeTR += len;
		
		if(g_u16DmaBufRxEnd + DMA_RECV_INTERV >= DMA_RECV_BUFSIZE)
		{
			g_u16DmaBufTail = g_u16DmaBufRxEnd;
			g_u16DmaBufRxEnd = 0;
		}
		
		DRV_DmaUartRxInit(u8PortNo, &g_u8DmaRxBuf[g_u16DmaBufRxEnd], (DMA_RECV_BUFSIZE - g_u16DmaBufRxEnd));

		//DMA_SetCurrDataCounter(pstDmaCfg->pstDmaStream, UART1_RECV_BUFSIZE);
		
		DMA_Cmd(pstDmaCfg->pstDmaStream, ENABLE);	
	}
	
	OSIntExit();		//退出中断
} 

void DMAStream_Interrupt(u8 u8PortNo)
{
	u8 u8GrpId = 0;		// 暂时定为0
	DMA_CFG_ST *pstDmaCfg = (DMA_CFG_ST *)(&g_stUartTxDmaCfg[u8PortNo][u8GrpId]);
	
	OSIntEnter(); 

	// TCIF为传输完成的中断事件标志
    if(DMA_GetITStatus(pstDmaCfg->pstDmaStream, g_u32TxDoneIntFlag[u8PortNo]) != RESET)   
    {  
        /* 清除标志位 */
		DMA_ClearITPendingBit(pstDmaCfg->pstDmaStream, g_u32TxDoneIntFlag[u8PortNo]);
		
        /* 关闭DMA */
        DMA_Cmd(pstDmaCfg->pstDmaStream, DISABLE);

		//USART_DMACmd(pstUsart(u8PortNo), USART_DMAReq_Tx, DISABLE);  //使能串口的DMA发送  
		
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
	u8 u8GrpId = 0;		// 暂时定为0

	if (u8GrpId)
	{
		// UART6对应的DMA中断服务函数
		DMAStream_Interrupt(5);
	}
}

#ifdef __cplusplus
}
#endif /* extern "C" */


