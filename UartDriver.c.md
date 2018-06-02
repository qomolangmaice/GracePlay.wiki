/****************************************************************************
File name	: UartDriver.c
Author		: m001602
Version		: V1.0	
Date		: 2018.04.12
Description	: 串口驱动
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

#include "DevId.h"
#include "GpioDriver.h"
#include "UartDriver.h"
#include "SysCfgDriver.h"
#include "DriverConfig.h"
#include "RccBusPeriphDriver.h"
#include "DmaUartDriver.h"

#include "stm32f4xx.h"
#include "stm32f4xx_usart.h"

#include "syslib.h"
#include "Usrtimer.h"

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

/*********************** 硬中断号定义 ***********************/
#define USART1_IRQChannel                    ((u8)0x25)  /* USART1 global Interrupt */
#define USART2_IRQChannel                    ((u8)0x26)  /* USART2 global Interrupt */
#define USART3_IRQChannel                    ((u8)0x27)  /* USART3 global Interrupt */
#define UART4_IRQChannel                     ((u8)0x34)  /* UART4 global Interrupt */
#define UART5_IRQChannel                     ((u8)0x35)  /* UART5 global Interrupt */
#define USART6_IRQChannel                    ((u8)0x47)  /* USART6 global Interrupt */

#define MAX_LINE_SIZE               		 ((u32)100)

typedef enum
{
	UNI_MODE      = 0,	/* 通用模式 	*/
	NINE_BIT_MODE = 1,	/* 第九位模式 */
	CUT_MODE      = 2,	/* 断帧模式	*/
} UART_MODE_E;

#define CUT_FRAME_TIMER_NAME	"Cut Frame Timer"
OS_TMR	g_stCutFrameTimer;

u8   g_ParityMode[UART_PORT_NUM];   /* 存储当前奇偶校验模式 */
const u32  USART_BASE_REG[UART_PORT_NUM] = {USART1_BASE, USART2_BASE, USART3_BASE, UART4_BASE, UART5_BASE, USART6_BASE};

const u32 pu32UartPeriph[UART_PORT_NUM]		//串口外设使能位 
        = {APB2Periph_USART1, APB1Periph_USART2, APB1Periph_USART3,
           APB1Periph_UART4,  APB1Periph_UART5,  APB2Periph_USART6};

const u32 pu32Bus[UART_PORT_NUM] = {RCC_APB2, RCC_APB1, RCC_APB1, RCC_APB1, RCC_APB1, RCC_APB2};	// 各总线偏移地址

const u32 pu32BusRst[UART_PORT_NUM] = {RCC_APB2RSTR, RCC_APB1RSTR, RCC_APB1RSTR, RCC_APB1RSTR, RCC_APB1RSTR, RCC_APB2RSTR};		// 各总线复位偏移地址

s8    g_ucPrintBuf[MAX_LINE_SIZE];

// 基于STM32的UART库对串口的序号抽象接口
#define pstUsart(PortNo)           ((USART_TypeDef *)(USART_BASE_REG[PortNo]))

// 基于寄存器对串口的序号抽象接口
#define pstUsartRegCfg(PortNo)      ((USART_REGS *)(USART_BASE_REG[PortNo]))

typedef struct 
{
    OS_FLAG_GRP  *pstUartRxEventFlagsGrp;	/* 接收任务事件标志组 	*/ 
    u32  u32RxEventFlag;					/* 接收事件标志	   	*/
    //VOS_SEMA_T  TxSemID;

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
    u8   u8Mode;							/* 串口模式 */
    u8   u8RxEventEnable;					/* 接收事件使能 */
	u8   u8RxEventStatus;					/* 接收事件状态 */
    u8   u8TxFinishFlag;					/* 发送完成标志 */
    u8   u8DmaEnable;						/* DMA使能 */
    u8   u8ErrDataRxEnable;					/* 错误数据接收使能 */

    u8   u8TimeThd;    						/* 表示接收超时阀值 */
    u8   u8TimeOut;    						/* 接收超时时间 */
    u16  u16RxCut;     						/* 当前帧断帧终点 */
} UART_PORTINFO;
UART_PORTINFO UartPort[UART_PORT_NUM] = {{NULL},{NULL},{NULL},{NULL},{NULL},{NULL}};

UART_BUF_ST stUartBuf[UART_PORT_NUM] = {{NULL},{NULL},{NULL},{NULL},{NULL},{NULL}};

typedef struct
{
    u16 u16TxPort;
    u16 u16RxPort;
}UART_PIN;

/*******************************************************************************
* Function Name 	: DRV_UartEnablePinStatus
* Description		: 串口使能管脚使用状态(RS485)
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: 返回USED表示有串口使能管脚; 返回NOT_USED表示没有串口使能管脚
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_UartEnablePinStatus(u8 u8PortNo)
{
    u16 u16EnaPort;
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
    
    u16EnaPort = pstUartCfg->u16EnablePin;

	#if 0
    if ((u16EnaPort != PORT_NULL) && (0 == pstUartCfg->u8HardDe))
	#else
	if (u16EnaPort != PORT_NULL)
	#endif
    {
		return USED;
    }

	return NOT_USED;
}

/*******************************************************************************
* Function Name 	: DRV_UartRecvEna
* Description		: 接收使能(RS485)
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_UartRecvEna(u8 u8PortNo)
{
    u16 u16EnaPort;
    volatile u8  i = 5;
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
    
    u16EnaPort = pstUartCfg->u16EnablePin;
    if(u16EnaPort != PORT_NULL)
    {
		#if 0
        if (0 == pstUartCfg->u8HardDe)
        {
            DRV_GpioPinWrite(u16EnaPort, pstUartCfg->u8Polar);
        }
        else
        {
            DRV_GpioPinWrite(u16EnaPort, GPIO_HIGH - pstUartCfg->u8Polar);
            while(i)
            {
                i--;
            }
            DRV_GpioPinWrite(u16EnaPort, pstUartCfg->u8Polar);
        }
		#else
		
		// 485使能管脚为低电平时，发送禁止，接收有效
		DRV_GpioPinWrite(u16EnaPort, pstUartCfg->u8Polar);
		#endif
    }
}

/*******************************************************************************
* Function Name 	: DRV_UartSendEna
* Description		: 发送使能(RS485)
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_UartSendEna(u8 u8PortNo)
{
    u16 u16EnaPort;
	
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
    
    u16EnaPort = pstUartCfg->u16EnablePin;

	#if 0
    if ((u16EnaPort != PORT_NULL) && (0 == pstUartCfg->u8HardDe))
	#else
	if (u16EnaPort != PORT_NULL)
	#endif
    {
		// 485使能管脚为高电平时，则发送有效，接收截止
        DRV_GpioPinWrite(u16EnaPort, GPIO_HIGH - pstUartCfg->u8Polar);	// FIXME!!
    }
}

/*******************************************************************************
* Function Name  	: DRV_UartRecChar
* Description    	: 将UART中断中接收的数据放到接收环形缓冲区中，并将接收事件标志置起来
* Input          	: u8PortNo: 端口号，u16RecData: 接收的字节数据
* Output         	: None
* Return         	: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_UartRecChar( u8 u8PortNo,u16 u16RecData)
{
	OS_ERR err;
	
    if(NINE_BIT_MODE == UartPort[u8PortNo].u8Mode)    /* 9bit rec enable */
    {
        UartPort[u8PortNo].pu8RxBuf[UartPort[u8PortNo].u16RxHead++] = (u8)u16RecData;
        if (UartPort[u8PortNo].u16RxHead >= UartPort[u8PortNo].u16RxBufLen)
        {
            UartPort[u8PortNo].u16RxHead = 0;
        }
        UartPort[u8PortNo].pu8RxBuf[UartPort[u8PortNo].u16RxHead++] = (u8)(u16RecData >> 8);
        if (UartPort[u8PortNo].u16RxHead >= UartPort[u8PortNo].u16RxBufLen)
        {
            UartPort[u8PortNo].u16RxHead = 0;
        }
        //g_stUartChanInfo[u8PortNo].stUartRxTxInfo.u32ReceiveOkBytes += 2;
        #if 0
        if((YES == UartPort[u8PortNo].u8RxEventEnable) && 
		   (RECV_READY_STATUS == UartPort[u8PortNo].u8RxEventStatus))   /*事件通知的方式*/
		#else
		if((YES == UartPort[u8PortNo].u8RxEventEnable))   /*事件通知的方式*/
		#endif
        {
			// 当任务完成读取当前缓冲区中的一帧数据后，接收数据状态才会转变为准备接收数据的状态，这个时候才产生Post事件
			UartPort[u8PortNo].u8RxEventStatus = RECVING_STATUS;
			
            //向事件标志组UartRxEventFlags发送标志
			OSFlagPost((OS_FLAG_GRP *)(UartPort[u8PortNo].pstUartRxEventFlagsGrp),
					   (OS_FLAGS)UartPort[u8PortNo].u32RxEventFlag,
					   (OS_OPT	  )OS_OPT_POST_FLAG_SET,
		               (OS_ERR*	  )&err);
        }
        if(UartPort[u8PortNo].u16RxHead == UartPort[u8PortNo].u16RxTail)/*软FIFO溢出处理*/
        {
            //g_stUartChanInfo[u8PortNo].stUartOamInfo.u8SDosTimes++;
        }        
    }
    else if(UNI_MODE == UartPort[u8PortNo].u8Mode)
    {
		//DEBUG_TRACE;
        UartPort[u8PortNo].pu8RxBuf[UartPort[u8PortNo].u16RxHead++] = (u8)u16RecData;
		//DEBUG_TRACE;
        if (UartPort[u8PortNo].u16RxHead >= UartPort[u8PortNo].u16RxBufLen)
        {
            UartPort[u8PortNo].u16RxHead = 0;
        }
        //g_stUartChanInfo[u8PortNo].stUartRxTxInfo.u32ReceiveOkBytes++;

		//DEBUG_TRACE;

		#if 0
		if (YES != UartPort[u8PortNo].u8RxEventEnable) 
		{
			return ;
		}

		//DEBUG_TRACE;
		
        if((RECV_READY_STATUS == UartPort[u8PortNo].u8RxEventStatus) || (RECV_END_STATUS == UartPort[u8PortNo].u8RxEventStatus))   /*事件通知的方式*/
		#else
		if((YES == UartPort[u8PortNo].u8RxEventEnable))   /*事件通知的方式*/
		#endif
        {
			//DEBUG_TRACE;
			
			// 当任务完成读取当前缓冲区中的一帧数据后，接收数据状态才会转变为准备接收数据的状态，这个时候才产生Post事件
			UartPort[u8PortNo].u8RxEventStatus = RECVING_STATUS;
			
			//向事件标志组UartRxEventFlags发送标志
			OSFlagPost((OS_FLAG_GRP *)(UartPort[u8PortNo].pstUartRxEventFlagsGrp),
					   (OS_FLAGS)UartPort[u8PortNo].u32RxEventFlag,
					   (OS_OPT	  )OS_OPT_POST_FLAG_SET,
		               (OS_ERR*	  )&err);
        }
        
        if(UartPort[u8PortNo].u16RxHead == UartPort[u8PortNo].u16RxTail)/*软FIFO溢出处理*/
        {
           // g_stUartChanInfo[u8PortNo].stUartOamInfo.u8SDosTimes++;
        }
		//DEBUG_TRACE;
    }
    else if(CUT_MODE == UartPort[u8PortNo].u8Mode)//CUT_MODE
    {
		UartPort[u8PortNo].pu8RxBuf[UartPort[u8PortNo].u16RxHead++] = (u8)u16RecData;
		
        if((UartPort[u8PortNo].u16RxHead == UartPort[u8PortNo].u16RxCut)&&
           (UartPort[u8PortNo].u16RxHead != UartPort[u8PortNo].u16RxTail))//表明已断帧，但APP没读
        {
            #if 0
	        if((YES == UartPort[u8PortNo].u8RxEventEnable) && 
			   (RECV_END_STATUS == UartPort[u8PortNo].u8RxEventStatus))   //事件通知的方式
			#else
			if((YES == UartPort[u8PortNo].u8RxEventEnable))   //事件通知的方式
			#endif
        	{
				// 当任务完成读取当前缓冲区中的一帧数据后，接收数据状态才会转变为准备接收数据的状态，这个时候才产生Post事件
				UartPort[u8PortNo].u8RxEventStatus = RECVING_STATUS;
				
				//DEBUG_TRACE;
	            //向事件标志组UartRxEventFlags发送标志
				OSFlagPost((OS_FLAG_GRP *)(UartPort[u8PortNo].pstUartRxEventFlagsGrp),
						   (OS_FLAGS)UartPort[u8PortNo].u32RxEventFlag,
						   (OS_OPT	  )OS_OPT_POST_FLAG_SET,
			               (OS_ERR*	  )&err);
            }
        }
        else
        {
            //UartPort[u8PortNo].pu8RxBuf[UartPort[u8PortNo].u16RxHead++] = (u8)u16RecData;
            if (UartPort[u8PortNo].u16RxHead >= UartPort[u8PortNo].u16RxBufLen)
            {
                UartPort[u8PortNo].u16RxHead = 0;
            }
            //g_stUartChanInfo[u8PortNo].stUartRxTxInfo.u32ReceiveOkBytes++;
            UartPort[u8PortNo].u8TimeOut = 0;//断帧时间清0
            if(UartPort[u8PortNo].u16RxHead == UartPort[u8PortNo].u16RxTail)/*软FIFO溢出处理*/
            {
               // g_stUartChanInfo[u8PortNo].stUartOamInfo.u8SDosTimes++;
            }
        }
    }

	//DEBUG_TRACE;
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
#if 0
static void DRV_SetDmaTxData(u8 u8PortNo, u16 u16Length)
{
    u32 i = 0;
    u16 u16Parity = 0x0000;
    u16 u16TxHead = 0;
    u8 *pu8TxDataTmp = NULL;
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	if (u16Length > pstUartCfg->u16DmaTxLen)
	{
		ERR_TRACE;
		return ;
	}

    if (PARITY_MARK == g_ParityMode[u8PortNo])
    {
        u16Parity = 0x0100;
    }
    pu8TxDataTmp = pstUartCfg->pu8DmaTxBuf;
    u16TxHead = UartPort[u8PortNo].u16TxHead;

	//printf("u16Length: %d\r\n", u16Length);
    for(i = 0; i < u16Length; i++)       // 读取指定长度的数据
    {
        if(UartPort[u8PortNo].u16TxTail == u16TxHead) //发送FIFO中没有数据，则结束数据读取
        {
            break;
        } 

        pu8TxDataTmp[i] = u16Parity | UartPort[u8PortNo].pu8TxBuf[UartPort[u8PortNo].u16TxTail++];
        if(UartPort[u8PortNo].u16TxTail >= UartPort[u8PortNo].u16TxBufLen) // 发送FIFO发送指针指到FIFO末尾则将指针指向FIFO头
        {
            UartPort[u8PortNo].u16TxTail = 0;
        }
		//printf("%d ", pu8TxDataTmp[i]);
    }
	//printf("\r\n");

	//printf("pu8TxDataTmp: %s\r\n", pu8TxDataTmp);

	//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);

	// 串口DMA方式发送数据
    DRV_DmaUartTx(u8PortNo, pu8TxDataTmp, i);
}
#endif

/*******************************************************************************
* Function Name 	: DRV_SetTxData
* Description		: 设置发送数据第九位并发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_SetTxData(u8 u8PortNo)
{
    u32 temp = 0;

	#if 0
    if(YES == UartPort[u8PortNo].u8DmaEnable)
    {
        DRV_SetDmaTxData(u8PortNo);
        return;
    }
	#endif

    temp = UartPort[u8PortNo].pu8TxBuf[UartPort[u8PortNo].u16TxTail];
	
	// 如果设置了第九位模式，则对第九位特殊处理
    if (PARITY_MARK == g_ParityMode[u8PortNo])
    {
        temp |= 0x00000100;
    }
    else 
    {
        if (PARITY_SPACE == g_ParityMode[u8PortNo])
        {
            temp &= 0xFFFFFEFF;
        }
    }

	// 在 USART_DR 寄存器中写入要发送的数据(该操作将清零 TXE 位)
	USART_SendData(pstUsart(u8PortNo), temp);
	
    UartPort[u8PortNo].u16TxTail++;
    if (UartPort[u8PortNo].u16TxTail >= UartPort[u8PortNo].u16TxBufLen)
    {
        UartPort[u8PortNo].u16TxTail = 0;
    }
}

/*******************************************************************************
* Function Name 	: DRV_UartSendChar
* Description		: UART中断中发送数据
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void DRV_UartSendChar(u8 u8PortNo)
{    
	s32 s32Ret = 0;
	
    if (UartPort[u8PortNo].u16TxHead != UartPort[u8PortNo].u16TxTail)
    {
        DRV_SetTxData(u8PortNo); /* 填充数据到硬件数据寄存器 */
    }
    else
    {
        // “发送数据寄存器为空”中断禁用
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_TXE, DISABLE);

		s32Ret = DRV_UartEnablePinStatus(u8PortNo);
		if (s32Ret == USED)
		{
			// “发送数据完成”中断使能
			USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, ENABLE);
		}
    }
}

/*******************************************************************************
* Function Name 	: UsartInterrupt
* Description		: 串口中断处理函数
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void UsartInterrupt(u8 u8PortNo)
{    
	u16 u16Data = 0; 

	// “读取数据寄存器不为空”中断标志位RXNE已置为1，表示已准备好读取接收到的数据
	if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_RXNE) != RESET)
	{
		// 从硬件FIFO中获取一个字节数据
		u16Data = USART_ReceiveData(pstUsart(u8PortNo));

		// 将接收数据存到接收环形缓冲区
		DRV_UartRecChar(u8PortNo, u16Data);

		// 清除接收中断标志位
		USART_ClearITPendingBit(pstUsart(u8PortNo), USART_IT_RXNE);
	}

	// “发送数据寄存器为空”中断标志位TXE已置为1, 表示数据传输到移位寄存器
	if(USART_GetITStatus(pstUsart(u8PortNo), USART_IT_TXE) != RESET)
    {
		// 执行发送
		DRV_UartSendChar(u8PortNo);

		// 清除“发送数据寄存器为空”中断标志位TXE
		USART_ClearITPendingBit(pstUsart(u8PortNo), USART_IT_TXE);  
    }
	// “发送完成”中断标志位TC已置为1，表示传送已完成
    else if (USART_GetITStatus(pstUsart(u8PortNo), USART_IT_TC) != RESET)
    {
    	// 清除“发送完成”中断标志位TC
        USART_ClearITPendingBit(pstUsart(u8PortNo), USART_IT_TC);
		
		// “发送完成”中断禁用
        USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, DISABLE);

		// 串口使能管脚接收使能
		DRV_UartRecvEna(u8PortNo);
    }
}

/*******************************************************************************
* Function Name 	: UART_Interrupt
* Description		: 串口中断处理函数
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void UART_Interrupt(u8 u8PortNo)
{    	
	//USART_TypeDef* USARTx = pstUsart(u8PortNo);
	
	// 进入UCOSIII的中断
	OSIntEnter();
	
	if (YES == UartPort[u8PortNo].u8DmaEnable)
	{
		//printf("%d\r\n", USARTx->SR);
		//printf("%d\r\n", USARTx->CR1);  // CR1寄存器的值正常情况系为8220: 0000 0000 0000 0000 0010 0000 0001 1100
		UsartDmaInterrupt(u8PortNo);
	}
	else
	{
		UsartInterrupt(u8PortNo);
	}

	// 退出UCOSIII的中断
	OSIntExit();
}

// 所有的中断服务函数名对应了startup_stm32f40xx.s中的函数名
void USART1_IRQHandler(void)
{
	UART_Interrupt(0);
}
void USART2_IRQHandler(void) 
{
	DRV_GpioPinWrite(PORTE(1), GPIO_HIGH);
    UART_Interrupt(1);
	DRV_GpioPinWrite(PORTE(1), GPIO_LOW);
}
void USART3_IRQHandler(void) 
{
    UART_Interrupt(2);
}
void UART4_IRQHandler(void) 
{
    UART_Interrupt(3);
}
void UART5_IRQHandler(void) 
{
    UART_Interrupt(4);
}

//	USART6 暂时用的DMA
void USART6_IRQHandler(void) 	
{
    UART_Interrupt(5);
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
static void DRV_InitUartInfo(u8 u8PortNo)
{
	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
	
	if (pstUartPinCfg->u8UartCommMode == INT_MODE)	// 普通中断方式
	{
		memset(UartPort[u8PortNo].pu8TxBuf, 0, UartPort[u8PortNo].u16TxBufLen);		// FIXME!! - 换成安全函数库
		memset(UartPort[u8PortNo].pu8RxBuf, 0, UartPort[u8PortNo].u16RxBufLen);		// FIXME!! - 换成安全函数库
	}
	
	UartPort[u8PortNo].u16TxHead    = 0;
    UartPort[u8PortNo].u16TxTail    = 0;
    UartPort[u8PortNo].u16TxNeedLen = 0;
	UartPort[u8PortNo].u16RxHead    = 0;
    UartPort[u8PortNo].u16RxTail    = 0;
    UartPort[u8PortNo].pstUartRxEventFlagsGrp = NULL;
    UartPort[u8PortNo].u32RxEventFlag = 0x0;
    UartPort[u8PortNo].u8RxEventEnable = NO;
	UartPort[u8PortNo].u8RxEventStatus = RECV_READY_STATUS;
    UartPort[u8PortNo].u8ErrDataRxEnable = 0;
    UartPort[u8PortNo].u8DmaEnable = NO;
    UartPort[u8PortNo].u8InSending = NO;
    UartPort[u8PortNo].u8InReading = NO;
    UartPort[u8PortNo].u8Mode = UNI_MODE;	// 默认模式为通用模式
    UartPort[u8PortNo].u8TxFinishFlag = 0;
    //UartPort[u8PortNo].u8TimeThd = 0;		// DRV_InitUartInfo()函数之前，在设置波特率时已经设置u8TimThd断帧超时时间，此处不能再初始化为0!!
    UartPort[u8PortNo].u8TimeOut = 0;
    UartPort[u8PortNo].u16RxCut = 0;
}

/*******************************************************************************
* Function Name 	: InitRxTxBuf
* Description		: 初始化串口的接收环形队列缓冲区和发送环形队列缓冲区
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR_NO_MEMORY
* Author			: 
* Others			: None
********************************************************************************/
static s32  DRV_InitUartBuf(u8 u8PortNo, u8 u8UartCommMode)
{
	// 仅使用串口中断不使用DMA的情况下才初始化缓冲区
	if (u8UartCommMode != INT_MODE)
	{
		return DRV_ERR1;
	}
	
    /* 第一次初始化需要申请pu8TxBuf资源 */
    if (NULL == UartPort[u8PortNo].pu8TxBuf)
    {
        UartPort[u8PortNo].u16TxBufLen = (u16)UART_TXBUFF_DEFAULT_SIZE;
        UartPort[u8PortNo].pu8TxBuf = (u8 *)safe_malloc(UartPort[u8PortNo].u16TxBufLen);
        if (NULL == UartPort[u8PortNo].pu8TxBuf)
        {
            ERR_TRACE;
            return DRV_ERR_NO_MEMORY;
        }
    }

    /* 第一次初始化需要申请pu8RxBuf资源 */
    if (NULL == UartPort[u8PortNo].pu8RxBuf)
    {
        UartPort[u8PortNo].u16RxBufLen = (u16)UART_RXBUFF_DEFAULT_SIZE;
        UartPort[u8PortNo].pu8RxBuf = (u8 *)safe_malloc(UartPort[u8PortNo].u16RxBufLen);
        if (NULL == UartPort[u8PortNo].pu8RxBuf)
        {
            ERR_TRACE;
            return DRV_ERR_NO_MEMORY;
        }
    }
	
    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_UartCutTimer
* Description		: 断帧定时处理函数
* Input 			: pArg: 定时器外部传参，此函数没用到
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void DRV_UartCutTimer(void *pArg)
{
    u32 i = 0;
    UART_PORTINFO *pInfo = NULL;

	OS_ERR err;

	//DEBUG_TRACE;

    for(i = 0; i < UART_PORT_NUM; i++)
    {
        pInfo = UartPort + i;
        if(pInfo->u8Mode != CUT_MODE)
        {
            continue;
        }
        if(pInfo->u16RxHead == pInfo->u16RxCut)//没有新收到数据
        {
            continue;
        }
		
        pInfo->u8TimeOut++;

		if(pInfo->u8TimeOut > pInfo->u8TimeThd)//接收超时
        {
			//printf("pInfo->u8TimeThd = %d\r\n", pInfo->u8TimeThd);
			//DEBUG_TRACE;
            pInfo->u8TimeOut = 0;
            pInfo->u16RxCut = pInfo->u16RxHead;//产生断帧
            if(YES == pInfo->u8RxEventEnable)   //事件通知的方式
            {
				//向事件标志组UartRxEventFlags发送标志
				OSFlagPost((OS_FLAG_GRP *)(pInfo->pstUartRxEventFlagsGrp),
						   (OS_FLAGS)pInfo->u32RxEventFlag,
						   (OS_OPT	  )OS_OPT_POST_FLAG_SET,
						   (OS_ERR*	  )&err);       
				//printf("flag = %d\r\n", pInfo->pstUartRxEventFlagsGrp->Flags);
			}
        }
    }
}

/*******************************************************************************
* Function Name 	: DRV_InitCutTimer
* Description		: 初始化断帧定时处理函数
* Input 			: None
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_InitCutTimer(void)
{
	DEBUG_TRACE;

	#if 0
	OSTmrCreate(&g_stCutFrameTimer,									//定时器                	
				(CPU_CHAR	*)(CUT_FRAME_TIMER_NAME),				//定时器名字
            	(OS_TICK	 )(0),									//初始化延时时间
            	(OS_TICK	 )(FIVE_MS_PERIOD),          			//定时器运行周期
            	OS_OPT_TMR_PERIODIC, 								//周期模式
            	(OS_TMR_CALLBACK_PTR)(DRV_UartCutTimer),			//定时器回调函数
            	NULL,												//参数
            	(OS_ERR *)(NULL));									//返回的错误码	

	//开启定时器
    OSTmrStart(&g_stCutFrameTimer, (OS_ERR *)(NULL));	
	#else

	//GetTimer(DRV_UartCutTimer, NULL, 1, TIMER_USED);

	#endif
                	
    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: UartSendTriger
* Description		: 发送使能
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static void UartSendTriger(u8 u8PortNo)
{
	USART_ITConfig(pstUsart(u8PortNo), USART_IT_TXE, ENABLE);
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
static u16 DRV_PushTxData(u8 u8PortNo, u8 *pu8TxBuf, u16 u16Length)
{
    //u8  u8FirstFlag = 0;
    u16 i = 0, u16Cnt = 0, u16HeadTemp = 0;
	
    /* 判断是否需要填充数据触发发送完成中断 */
	#if 0
    if (UartPort[u8PortNo].u16TxHead == UartPort[u8PortNo].u16TxTail)
    {
        u8FirstFlag = 1;
    }
    #endif

    for (i = 0; i < u16Length; i++)
    {
        //判断环形缓冲区是否满
        u16HeadTemp = UartPort[u8PortNo].u16TxHead + 1;
        if(u16HeadTemp >= UartPort[u8PortNo].u16TxBufLen)
        {
            u16HeadTemp = 0;
        }

        if(u16HeadTemp == UartPort[u8PortNo].u16TxTail)
        {
            break;
        }
        
        UartPort[u8PortNo].pu8TxBuf[UartPort[u8PortNo].u16TxHead] = pu8TxBuf[i];
        UartPort[u8PortNo].u16TxHead++;
        if (UartPort[u8PortNo].u16TxHead >= UartPort[u8PortNo].u16TxBufLen)
        {
            UartPort[u8PortNo].u16TxHead = 0;
        }
        u16Cnt++;
    }

	DRV_UartSendEna(u8PortNo);

	if(YES == UartPort[u8PortNo].u8DmaEnable)	// DMA方式发送数据
    {
        //DRV_SetDmaTxData(u8PortNo, u16Length);
    }
	else	// 中断方式发送数据
	{
		UartSendTriger(u8PortNo);
	}
	
    //g_stUartChanInfo[u8PortNo].stUartRxTxInfo.u32SendOkBytes += u16Cnt;
    
    return u16Cnt;
}

/*******************************************************************************
* Function Name 	: DRV_UartWaitIdle
* Description		: 等待收发完成，退出时为关中断状态，且读写标志都为NO
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
				  puvIntSave: 中断标志
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_UartWaitIdle(u8 u8PortNo, UINTPTR *puvIntSave)
{
    UINTPTR uvIntSave;
    //最多等5秒 2400波特率下，发送1000字节需要4秒
    u32 u32MaxWaite = 5000;	

    /* 最理想情况下是等待读写标志都置为NO */
    uvIntSave = uniIntDisable(); 
    while((UartPort[u8PortNo].u8InReading != NO) || (UartPort[u8PortNo].u8InSending != NO))
    {
        uniIntRestore(uvIntSave);
        BareDelayMS(1);	/* 操作系统没起来时，读写标志不会置位 */
        u32MaxWaite--;
        if(0 == u32MaxWaite)
        {
            return DRV_ERR1;
        }
        uvIntSave = uniIntDisable(); 
    }
    *puvIntSave = uvIntSave;
    
    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_UartMuxCfg
* Description		: UART的多路复用功能配置
* Input 			: u8PortNo: 串口ID
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_UartMuxCfg(u8 u8PortNo)
{
	UART_MUX_ST *pstUartMux = (UART_MUX_ST *)pstUartMuxCfg->pstUartMux + u8PortNo;

	//DEBUG_TRACE;

	// 注意: 所有管脚对应的时钟使能在初始化所有GPIO时钟已经配置过

	DRV_GpioPinInit(pstUartMux->u16MuxAPin, GPIO_Mode_OUT, GPIO_OType_PP, GPIO_PuPd_UP, pstUartMux->u8PinStatus);
	DRV_GpioPinInit(pstUartMux->u16MuxBPin, GPIO_Mode_OUT, GPIO_OType_PP, GPIO_PuPd_UP, pstUartMux->u8PinStatus);
	DRV_GpioPinInit(pstUartMux->u16MuxCPin, GPIO_Mode_OUT, GPIO_OType_PP, GPIO_PuPd_UP, pstUartMux->u8PinStatus);

	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_UartGpioCfg
* Description		: 初始化串口GPIO
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_UartGpioCfg(u8 u8PortNo)
{
    u8 u8Port = 0;
    const UART_PIN stUartPin[UART_PORT_NUM][3] = {
                /* UART1 */     {{PORTA(9), PORTA(10)},{PORTB(6),PORTB(7)  },{0,0}},
                /* UART2 */     {{PORTA(2), PORTA(3) },{PORTD(5),PORTD(6)  },{PORTA(2),PORTD(6)}},
                /* UART3 */     {{PORTC(10),PORTC(11)},{PORTB(10),PORTB(11)},{PORTD(8),PORTD(9)}},
                /* UART4 */     {{PORTA(0), PORTA(1) },{PORTC(10),PORTC(11)},{0,0}},
                /* UART5 */     {{PORTC(12),PORTD(2)}, {0,0},                {0,0}},
                /* UART6 */     {{PORTC(6), PORTC(7) },{PORTG(14),PORTG(9)}, {0,0}}};
    const u8 u8PortCfg[UART_PORT_NUM] = {GPIO_AF_USART1,GPIO_AF_USART2,GPIO_AF_USART3,
                              			 GPIO_AF_UART4, GPIO_AF_UART5, GPIO_AF_USART6};
    //const u8 u8AfMode[] = {AF_PPPU_MODE, AF_ODPU_MODE};
    const GPIOOType_TypeDef eAfMode[] = {GPIO_OType_PP, GPIO_OType_OD};
    const u8 u8GrpNum[UART_PORT_NUM] = {1,2,2,1,0,2};
    u16 u16EnaPort = 0;
	u8 u8UartMuxStatus = 0; 
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;

	// 串口的管脚组号
    u8Port = pstUartCfg->u8Port;

	// UART的多路复用是否开启
	u8UartMuxStatus = pstUartCfg->u8UartMuxStatus;
		
	if((u8Port > u8GrpNum[u8PortNo]) || (pstUartCfg->u8AfMode >= sizeof(eAfMode)))
	//if((0 == u8Port) || (u8Port > u8GrpNum[u8PortNo]) || (pstUartCfg->u8AfMode >= sizeof(eAfMode)) || (u8UartMuxStatus > MUX_ON))
    {
        ERR_TRACE;
        return DRV_ERR1;
    }
	
	if (MUX_ON == u8UartMuxStatus)
	{
		DRV_UartMuxCfg(u8PortNo);
	}

	// UART的管脚复用
    DRV_PinRemapConfig(stUartPin[u8PortNo][u8Port].u16TxPort, u8PortCfg[u8PortNo]);
    DRV_PinRemapConfig(stUartPin[u8PortNo][u8Port].u16RxPort, u8PortCfg[u8PortNo]);

	// UART管脚初始化
	DRV_GpioPinInit(stUartPin[u8PortNo][u8Port].u16TxPort, GPIO_Mode_AF, eAfMode[pstUartCfg->u8AfMode], GPIO_PuPd_UP, GPIO_HIGH);
	DRV_GpioPinInit(stUartPin[u8PortNo][u8Port].u16RxPort, GPIO_Mode_AF, eAfMode[pstUartCfg->u8AfMode], GPIO_PuPd_UP, GPIO_LOW);

	// UART的收发控制管脚，主要针对RS485
    u16EnaPort = pstUartCfg->u16EnablePin;
    if(u16EnaPort != PORT_NULL)	
    {
		// 485使能管脚为低电平时，发送禁止，接收有效
        //DRV_GpioPinInit(u16EnaPort,OUT_PP_MODE, pstUartCfg->u8Polar);
		DRV_GpioPinInit(u16EnaPort, GPIO_Mode_OUT, GPIO_OType_PP, GPIO_PuPd_UP, pstUartCfg->u8Polar);
    }

    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_UartGpioCfg
* Description		: 设置UART的波特率、停止位、奇偶校验位和字长
* Input 			: u8PortNo: 端口号，值不能大于UART_MAX_NUM 规定的值
				  pstUartCfg: 串口配置信息
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_SetUartCfg(u8 u8PortNo, UART_CFG *pstUartCfg)
{
	USART_InitTypeDef USART_InitStructure;

	if (NULL == pstUartCfg || pstUartCfg->u32BaudRate == 0)
	{
		ERR_TRACE;
		return DRV_ERR1;
	}

	USART_InitStructure.USART_BaudRate = pstUartCfg->u32BaudRate;//波特率设置
	USART_InitStructure.USART_StopBits = pstUartCfg->u8StopBits;//一个停止位
	USART_InitStructure.USART_Parity = pstUartCfg->u8Parity;	//无奇偶校验位
	USART_InitStructure.USART_WordLength = pstUartCfg->u8WordLength;
	USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;//无硬件数据流控制
	USART_InitStructure.USART_Mode = USART_Mode_Rx | USART_Mode_Tx;	//收发模式
	USART_Init(pstUsart(u8PortNo), &USART_InitStructure); //初始化串口1

	// 断帧超时时间3.5字节再加2ms, 波特率高的计算的超时时间小于1ms,所以考虑增加了2ms的余量
	UartPort[u8PortNo].u8TimeThd = (u8)((3.5 * 11 * 1000) / pstUartCfg->u32BaudRate) + 2;	

	return DRV_OK;
}

/***************************************************************************************************
Function: DRV_SetTxBuffSize
Description: 设置发送FIFO大小
Input: u8PortNo-->>串口ID号
       u32TxBuffSize:设置的发送FIFO大小，值不能大于UART_TXBUFF_MAX_SIZE 规定的值
Output: None
Returns: 0:成功；
        -1:u32TxBuffSize大于最大值UART_TXBUFF_MAX_SIZE，或者==0，或者，当前Buffer为空
        -2:UART正在发送中；
        其他:内存申请或释放失败
Others: None
***************************************************************************************************/
static s32 DRV_SetTxBuffSize(u8 u8PortNo, u32 u32TxBuffSize)
{
    UINTPTR    uvIntSave;
    u8 *pu8TxBuf    = UartPort[u8PortNo].pu8TxBuf;  /* 备份之前申请的pu8TxBuf资源 */
    u8 *pu8TxBufTmp = NULL;

    if ((u32TxBuffSize > UART_TXBUFF_MAX_SIZE) || (0 == u32TxBuffSize) || (NULL == pu8TxBuf))
    {
        ERR_TRACE;
        return DRV_ERR1;   
    }

    /* 设置BUFF大小和当前一致，则直接返回 */
    if (u32TxBuffSize == (u32)(UartPort[u8PortNo].u16TxBufLen))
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
    UartPort[u8PortNo].pu8TxBuf     = pu8TxBufTmp;
    UartPort[u8PortNo].u16TxBufLen  = (u16)u32TxBuffSize;
    UartPort[u8PortNo].u16TxHead    = 0;
    UartPort[u8PortNo].u16TxTail    = 0;
    uniIntRestore(uvIntSave);

    /* 释放之前申请的pu8TxBuf资源 */
	(void)safe_free(pu8TxBuf);
    return DRV_OK;
}

/***************************************************************************************************
Function: DRV_SetRxBuffSize
Description: 设置接收FIFO大小
Input: u8PortNo-->>串口ID号
       u32RxBuffSize:设置的接收FIFO大小，值不能大于UART_RXBUFF_MAX_SIZE 规定的值
Output: None
Returns: 0:成功；
        -1:u32RxBuffSize大于最大值UART_RXBUFF_MAX_SIZE，或者==0，或者，当前Buffer为空
        -2:UART正在接收数据中；
        其他:内存申请或释放失败
Others: None
***************************************************************************************************/
static s32 DRV_SetRxBuffSize(u8 u8PortNo,u32 u32RxBuffSize)
{
    UINTPTR    uvIntSave;
    u8 *pu8RxBuf    = UartPort[u8PortNo].pu8RxBuf;  /* 备份之前申请的pu8RxBuf资源 */
    u8 *pu8RxBufTmp = NULL;

    if ((u32RxBuffSize > UART_RXBUFF_MAX_SIZE) || (0 == u32RxBuffSize) || (NULL == pu8RxBuf))
    {
        ERR_TRACE;
        return DRV_ERR1;   
    }

    /* 设置BUFF大小和当前一致，则直接返回 */
    if (u32RxBuffSize == (u32)(UartPort[u8PortNo].u16RxBufLen))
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
    UartPort[u8PortNo].pu8RxBuf    = pu8RxBufTmp;
    UartPort[u8PortNo].u16RxBufLen = (u16)u32RxBuffSize;
    UartPort[u8PortNo].u16RxHead   = 0;
    UartPort[u8PortNo].u16RxTail   = 0;
    UartPort[u8PortNo].u8TimeOut   = 0;
    UartPort[u8PortNo].u16RxCut   = 0;
    uniIntRestore(uvIntSave);

    /* 释放之前申请的pu8RxBuf资源 */
    //(void)uniMemFree(OS_MID_DEVICE, pu8RxBuf);
    safe_free(pu8RxBuf);
    return DRV_OK;
}


/*****************************************************************************
 函   数  名  : DRV_SetUartBaude
 功能描述  : 改变串口的波特率
 输入参数  : u8UartPort:端口号
           : Baude :串口的波特率
 输出参数  : 无
 返   回  值  : 无
*****************************************************************************/
static void DRV_SetUartBaude(u8 u8PortNo, u32 u32BaudRate)
{	
	float fTmp;
	u32 u32ApbClk2 = 0;
	u16 u16Mantissa;
	u16 u16Fraction;	

	u32ApbClk2 = 84;
	
	fTmp = (float)(u32ApbClk2 * 1000000) / (u32BaudRate * 16);	//得到USARTDIV
	u16Mantissa = fTmp;				 			//得到整数部分
	u16Fraction = (fTmp - u16Mantissa) * 16; 	//得到小数部分
    u16Mantissa <<= 4;
	u16Mantissa += u16Fraction; 

	/* Write to USART BRR */
    pstUsartRegCfg(u8PortNo)->USART_BRR  = (u16)u16Mantissa;
	
	// 断帧超时时间3.5字节再加2ms, 波特率高的计算的超时时间小于1ms,所以考虑增加了2ms的余量
	UartPort[u8PortNo].u8TimeThd = (u8)((3.5 * 11 * 1000) / u32BaudRate) + 2;	
}

/*****************************************************************************
 函   数  名  : DRV_SetUartStopBit
 功能描述  : 设置停止位的个数
 输入参数  : u8UartPort:端口号
           : u32StopBit :停止位个数

 输出参数  : 无
 返   回  值  : 无
*****************************************************************************/
static s32 DRV_SetUartStopBit(u8 u8PortNo,u32 u32StopBit)
{   
    UINTPTR uvIntSave;

    if((UART_StopBits_1 != u32StopBit) && (UART_StopBits_2 != u32StopBit))
    {
        ERR_TRACE;
        return DRV_ERR1;
    }

    //不用增加TaskDelay，因为会在OS起来前调用
    /*
    while(YES == UartPort[u8PortNo].u8InSending)    // 已经有任务在发送中
	{
        BareDelayMS(1);  // OS起来之前UartPort[u8PortNo].u8InSending不会是YES但又会调用DRV_SetUartMode的 
	}
	*/

    /* 设置停止位*/
    uvIntSave = uniIntDisable(); 
    pstUsartRegCfg(u8PortNo)->USART_CR2 &= (~USART_CR2_STOP);  
    pstUsartRegCfg(u8PortNo)->USART_CR2 |= (USART_CR2_STOP & (u32StopBit << 12));
    uniIntRestore(uvIntSave);

    return DRV_OK;
}

/***************************************************************************************************
Function: DRV_UartDmaEna
Description:dma使能
Input:   
Output: 
Returns:  
Others: 
***************************************************************************************************/
static s32 DRV_UartDmaEna(u8 u8PortNo, u8 u8Ena)
{
    UINTPTR uvIntSave;
    UART_PIN_CFG *pstUartCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
	u8 au8Buf[1] = {0};

    if(YES == u8Ena)
    {
		printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
		/*
        if((NULL == pstUartCfg->pu8DmaRxBuf) || (0 == pstUartCfg->u16DmaRxLen) ||
           (NULL == pstUartCfg->pu8DmaTxBuf) || (0 == pstUartCfg->u16DmaTxLen))
        {
            ERR_TRACE;
            return DRV_ERR1;
        }
        */
        //uvIntSave = uniIntDisable(); 

		if (pstUartCfg->u8UartCommMode == IDLE_DMA_MODE || pstUartCfg->u8UartCommMode == POLLING_MODE)
		{
        	UartPort[u8PortNo].u8DmaEnable = YES;
		}

		// 初始化串口DMA接收
		DRV_DmaUartRxInit(u8PortNo, au8Buf, 1);

		// 初始化串口DMA发送
		DRV_DmaUartTxInit(u8PortNo, au8Buf, 1);
		
		#if 0
        pstUsartRegCfg(u8PortNo)->USART_CR3 |= USART_CR3_DMAT;
        //DRV_DmaUartInit(u8PortNo, (u32)(pstUartCfg->pu8DmaTxBuf));
		#else
		//printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
		//DRV_DmaUartTxInit(u8PortNo, pstUartCfg->pu8DmaTxBuf, 0);
		#endif
        
        //uniIntRestore(uvIntSave);
		
        return DRV_OK;
    }
    else if(NO == u8Ena)
    {
        uvIntSave = uniIntDisable(); 
        UartPort[u8PortNo].u8DmaEnable = NO;
		
        pstUsartRegCfg(u8PortNo)->USART_CR3 &= ~USART_CR3_DMAT;
		
        uniIntRestore(uvIntSave);
        return DRV_OK;
    }
	
    ERR_TRACE;
    return DRV_ERR2;
}

/*****************************************************************************
 函   数  名  : DRV_SetUartMode
 功能描述  : 改变串口的工作方式
 输入参数  : u8UartPort:端口号
           : Mode :串口的工作模式

 输出参数  : 无
 返   回  值  : 无
*****************************************************************************/
static s32 DRV_SetUartMode(u8 u8PortNo,u32 Mode)
{	
    UINTPTR uvIntSave;

    //不用增加TaskDelay，因为会在OS起来前调用
    /*
    while(YES == UartPort[u8PortNo].u8InSending)    // 已经有任务在发送中
	{
        BareDelayMS(1);  // OS起来之前UartPort[u8PortNo].u8InSending不会是YES但又会调用DRV_SetUartMode的 
	}
	*/

    g_ParityMode[u8PortNo] = Mode;

	/* Write to USART CR1 */
    uvIntSave = uniIntDisable(); 
    pstUsartRegCfg(u8PortNo)->USART_CR1 &= (~USART_CR1_PCE);
    if (PARITY_NONE == Mode)
    {
        pstUsartRegCfg(u8PortNo)->USART_CR1 &= (~USART_CR1_M) ;     /* 8bit data */
    }
    else if (PARITY_EVEN == Mode)
    {        
        pstUsartRegCfg(u8PortNo)->USART_CR1 &= (~USART_CR1_PS);     /* even */
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_PCE;
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_M;
    }
    else if (PARITY_ODD == Mode)                             /* ODD */
    {        
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_PS;
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_PCE;
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_M;
    }
    else if (PARITY_MARK == Mode)                            /*强制为1*/
    {
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_M;
    }
    else if (PARITY_SPACE == Mode)
    {
        pstUsartRegCfg(u8PortNo)->USART_CR1 |= USART_CR1_M;		/*强制为0*/
    }
    else
    {
        uniIntRestore(uvIntSave);
        ERR_TRACE;
        return DRV_ERR1;
    }
    uniIntRestore(uvIntSave);
    return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_UartInit
* Description		: 初始化串口
* Input 			: u16UartId: 串口ID
				  pstUartCfg: 串口配置信息
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_UartInit(u16 u16UartId, UART_CFG *pstUartCfg)
{
	u8   u8PortNo = ID_TO_MINOR(u16UartId);
    //u32  u32Ret;
    s32   i32Ret = 0;
    static u8 u8Intflag[UART_PORT_NUM + 1]  = {0};

    /* 定义串口中断通道数组(存放各个串口中断源) */
    u8 USART_IRQChannel[UART_PORT_NUM]
        = {USART1_IRQChannel, USART2_IRQChannel, USART3_IRQChannel,
           UART4_IRQChannel,  UART5_IRQChannel,  USART6_IRQChannel};
	
    UINTPTR uvIntSave = 0;
	//USART_TypeDef* USARTx = pstUsart(u8PortNo);
	UART_PIN_CFG *pstUartPinCfg = (UART_PIN_CFG *)(pstUartDevCfg->pstUartPinCfg) + u8PortNo;
	
    /* 检验参数是否越界，越界返回错误 */
	if ((u16UartId < UART0_ID) ||  (u16UartId >= UART_NUM) || (NULL == pstUartCfg))
	{
		ERR_TRACE;
        return DRV_ERR1;
	} 

	/* 禁止串口 */
    i32Ret = DRV_UartWaitIdle(u8PortNo, &uvIntSave);
    if(i32Ret != DRV_OK)
    {
        ERR_TRACE;
        return DRV_ERR2;
    }

	// 注意: 所有串口对应的GPIO管脚初始化全部在系统初始化的时候处理
	
    /* 初始化串口的基本参数 */
	// 总线时钟使能
    DRV_RccBusPeriphClockCtl(pu32Bus[u8PortNo], pu32UartPeriph[u8PortNo], ENABLE);

    // 总线复位使能以及禁用	-- 极少数情况下对寄存器操作会导致卡死
	DRV_RccBusPeriphClockCtl(pu32BusRst[u8PortNo], pu32UartPeriph[u8PortNo], ENABLE);
	DRV_RccBusPeriphClockCtl(pu32BusRst[u8PortNo], pu32UartPeriph[u8PortNo], DISABLE);

	/* 管脚配置*/
    i32Ret = DRV_UartGpioCfg(u8PortNo);
    if(i32Ret != DRV_OK)
    {
        uniIntRestore(uvIntSave);
        ERR_TRACE;
        return DRV_ERR3;
    }

	/* 对具有USART功能的UART需要配置时钟 */
    if ((u8PortNo < 3) || (u8PortNo > 4))
    {
         //初始化时钟信号(不输出时钟信号到引脚)
        pstUsartRegCfg(u8PortNo)->USART_CR2 &= (~USART_CR2_CLKEN);
        pstUsartRegCfg(u8PortNo)->USART_CR2 &= (~USART_CR2_CPOL);
        pstUsartRegCfg(u8PortNo)->USART_CR2 |= USART_CR2_CPHA;
        pstUsartRegCfg(u8PortNo)->USART_CR2 &= (~USART_CR2_LBCL);

        // 禁止硬件流控制，UART4/5不存在这一位
        pstUsartRegCfg(u8PortNo)->USART_CR3 &= (~USART_CR3_CTSE);
        pstUsartRegCfg(u8PortNo)->USART_CR3 &= (~USART_CR3_RTSE);
    }
	
	DRV_SetUartCfg(u8PortNo, pstUartCfg);

	// 初始化接收环形队列缓冲区内存和发送环形队列缓冲区内存
	DRV_InitUartBuf(u8PortNo, pstUartPinCfg->u8UartCommMode);

    if (0 == u8Intflag[u8PortNo])
    {
		/* 为串口创建硬中断，并检验是否创建成功 */
        CreateInterrupt(USART_IRQChannel[u8PortNo], 3, 3, 2);
		
		/*
    	if(DRV_OK != u32Ret)
    	{
            uniIntRestore(uvIntSave);
    		ERR_TRACE;
            return DRV_ERR4;
    	}
		
		u32Ret = VOS_SemaCreate(0,0,0,(&(UartPort[u8PortNo].TxSemID)));
		if(VOS_OK != u32Ret)
		{
            uniIntRestore(uvIntSave);
			ERR_TRACE;
            return DRV_ERR5;
		}
		*/
        u8Intflag[u8PortNo] = 1;	// !!!FIXME - 待加信号量加锁 
    }

    if((u16UartId == pstUartDevCfg->u32DebugPort) && (0 == u8Intflag[UART_PORT_NUM]))
    {
		/*
        u32Ret = VOS_SemaCreate(0,1,0,&DebugSemId);
        if(VOS_OK != u32Ret)
        {
            uniIntRestore(uvIntSave);
            ERR_TRACE;
            return DRV_ERR6;
        }
        */
		u8Intflag[UART_PORT_NUM] = 1;	// !!!FIXME - 待加信号量加锁 
    }

	if (pstUartPinCfg->u8UartCommMode == INT_MODE)	// 普通中断方式
	{
		// 串口接收使能
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_RXNE, ENABLE);
	
		// 使能“发送数据寄存器为空”中断标志位的中断
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_TXE, ENABLE);

		// 使能串口
		USART_Cmd(pstUsart(u8PortNo), ENABLE); 
		printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	}
	else if (pstUartPinCfg->u8UartCommMode == IDLE_DMA_MODE)	// 使用DMA
	{
		// 串口接收使能
		//USART_ITConfig(pstUsart(u8PortNo), USART_IT_RXNE, ENABLE);
		
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_TC, DISABLE);
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_RXNE, DISABLE);
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_TXE, DISABLE);

		// 使能IDLE中断 
		USART_ITConfig(pstUsart(u8PortNo), USART_IT_IDLE, ENABLE);

		// 使能串口
		USART_Cmd(pstUsart(u8PortNo), ENABLE); 
		
		// 清除IDLE中断标志位
		USART_ClearFlag(pstUsart(u8PortNo), USART_FLAG_IDLE);

		// 清除IDLE中断标志位
		USART_ClearFlag(pstUsart(u8PortNo), USART_FLAG_ORE);

		//printf("CR1: 0x%X\r\n", USARTx->CR1); 
		
		printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__);
	}
	else if (pstUartPinCfg->u8UartCommMode == POLLING_MODE)
	{
		// 使能串口
		USART_Cmd(pstUsart(u8PortNo), ENABLE); 
	}

	//g_stUartChanInfo[u8PortNo].stUartOamInfo.u8InitOkTimes++;

	// 初始化全局控制信息
    DRV_InitUartInfo(u8PortNo);
	
    uniIntRestore(uvIntSave);

	printf("UartPort[%d].u8TimeThd = %d\r\n", u8PortNo, UartPort[u8PortNo].u8TimeThd);
	
	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_UartCtl
* Description		: 通过命令字控制串口的工作特性。
* Input 			: u16UartId: 串口ID
				  u8Cmd: 设置串口的命令字
				  pu32Arg: 外部传参
				  pstEventFlagsGrp: 事件标志组指针
* Output			: None
* Return			: 正常返回DRV_OK, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_UartCtl(u16 u16UartId, u8 u8Cmd, u32 *pu32Arg, OS_FLAG_GRP *pstEventFlagsGrp)
{
    u8 u8PortNo = ID_TO_MINOR(u16UartId);
    s32 i32Rtn = DRV_OK;
    UINTPTR uvIntSave;

    /* 检验参数是否越界，越界返回错误 */
	if ((u16UartId < UART0_ID) || (u16UartId >= UART_NUM) || (u8Cmd >= UART_CMD_NUM))
	{
		ERR_TRACE;
        return DRV_ERR1;
	}

	switch(u8Cmd)
	{
		case SET_UART_RECV_EVENT:
			if (YES == UartPort[u8PortNo].u8DmaEnable)
			{
				DRV_DmaUartCtl(u8PortNo, SET_UART_DMA_RX_EVENT, pu32Arg, pstEventFlagsGrp);
			}
			else
			{
	            uvIntSave = uniIntDisable(); 
	            UartPort[u8PortNo].pstUartRxEventFlagsGrp = pstEventFlagsGrp;
	            UartPort[u8PortNo].u32RxEventFlag         = *pu32Arg;
	            UartPort[u8PortNo].u8RxEventEnable 	  	  = YES;
	            uniIntRestore(uvIntSave);
			}
            break;
			
		case SET_UART_BAUDRATE:
            if (0 == *pu32Arg)   //增加波特率为0判断，防止后面除0错误
            {
                ERR_TRACE;
                return DRV_ERR1;
            }
    		DRV_SetUartBaude(u8PortNo, *pu32Arg);
    		break;   
			
		case SET_UART_PARITY_MODE:
            i32Rtn = DRV_SetUartMode(u8PortNo, *pu32Arg);
            break;

    	case SET_UART_9BITS_RECV:
            UartPort[u8PortNo].u8Mode = (*pu32Arg)&1;//0通用模式，1第九位模式
            break;
			
        case SET_UART_SEND_BUFF_LEN:
			if (YES == UartPort[u8PortNo].u8DmaEnable)
			{
				i32Rtn = DRV_DmaUartCtl(u8PortNo, SET_UART_DMA_TX_BUFF_LEN, pu32Arg, pstEventFlagsGrp);
			}
			else
			{
            	i32Rtn = DRV_SetTxBuffSize(u8PortNo, *pu32Arg);
			}
            break;
			
        case SET_UART_RECV_BUFF_LEN:
			if (YES == UartPort[u8PortNo].u8DmaEnable)
			{
				i32Rtn = DRV_DmaUartCtl(u8PortNo, SET_UART_DMA_RX_BUFF_LEN, pu32Arg, pstEventFlagsGrp);
			}
			else
			{
            	i32Rtn = DRV_SetRxBuffSize(u8PortNo, *pu32Arg);
			}
            break;
			
        //case SET_UART_HW_FLOW_MODE:
		//	break;
			
        case SET_UART_DMA_MODE:
            i32Rtn = DRV_UartDmaEna(u8PortNo, *pu32Arg);
            break;
			
        case SET_UART_STOPBITS:
            i32Rtn = DRV_SetUartStopBit(u8PortNo, *pu32Arg);
            break;  
			
        case SET_UART_RX_ERR_DATA_ON_OFF:
            if (*pu32Arg > 1)   //0、1
            {
                ERR_TRACE;
                return DRV_ERR1;
            }
            UartPort[u8PortNo].u8ErrDataRxEnable = *pu32Arg;
            break;

        case SET_UART_CUT_FRAME:
            uvIntSave = uniIntDisable(); 
            UartPort[u8PortNo].u16RxCut = UartPort[u8PortNo].u16RxHead;
            UartPort[u8PortNo].u16RxTail = UartPort[u8PortNo].u16RxHead;
            UartPort[u8PortNo].u8Mode = CUT_MODE;
            uniIntRestore(uvIntSave);
            i32Rtn = DRV_InitCutTimer();
            break;
			
    	default:
    		i32Rtn = -1;
    		break;
	}
	
	return i32Rtn;
}

/*******************************************************************************
* Function Name 	: DRV_UartRead
* Description		: 从串口的环形缓冲区中读取数据。
* Input 			: u16UartId: 串口ID
				  pRxBuf: 接收数据的缓冲区首地址。
				  u16Length: 要读取的数据字节长度
* Output			: None
* Return			: 正常返回u16Num :实际从FIFO中读取的字节数, 错误返回DRV_ERR1
* Author			: 
* Others			: None
********************************************************************************/
s32 DRV_UartRead(u16 u16UartId, u8 *pu8RxBuf, u16 u16Length)
{
    u16 u16Num;
    u8  u8PortNo = ID_TO_MINOR(u16UartId);
	u8 *pu8RxData = NULL;
    u16 *pu16ReadEnd = NULL;
    UINTPTR    uvIntSave;

    /* 检验参数是否越界，越界返回错误 */
    if ((NULL == pu8RxBuf) || (0 == u16Length))
    {
        //ERR_TRACE;
        return DRV_ERR1;
    }

    if ((u16UartId >= UART0_ID) && (u16UartId < UART6_ID))
    {
        goto do_stm32_uart;
    }

	// TODO: 此处写 其他基于串口的通信

do_stm32_uart:

	if(YES == UartPort[u8PortNo].u8DmaEnable)	// DMA方式接收数据
    {
        u16Num = DRV_DmaUartRx(u8PortNo, pu8RxBuf, u16Length);
		return u16Num;
    }
	
    /* 接收缓冲区未申请到内存 */
    if ((NULL == UartPort[u8PortNo].pu8RxBuf) || \
        (0 == UartPort[u8PortNo].u16RxBufLen) || \
        (UART_RXBUFF_MAX_SIZE < (u32)(UartPort[u8PortNo].u16RxBufLen)))
    {
        //ERR_TRACE;
        return DRV_ERR2;
    }

    /* 已经有待处理的接收数据 */
    uvIntSave = uniIntDisable(); 
    if (UartPort[u8PortNo].u8InReading != NO)
    {
        uniIntRestore(uvIntSave);
        //ERR_TRACE;
        return DRV_ERR3;
    }
    UartPort[u8PortNo].u8InReading = YES;
    pu8RxData = pu8RxBuf;
	
    if(CUT_MODE == UartPort[u8PortNo].u8Mode)
    {
        pu16ReadEnd = &UartPort[u8PortNo].u16RxCut;//断帧模式下读到u16RxCut结束
    }
    else
    {
        pu16ReadEnd = &UartPort[u8PortNo].u16RxHead;//其他模式下读到u16RxHead结束
    }
    uniIntRestore(uvIntSave);

    for(u16Num = 0; u16Num < u16Length; u16Num++)       /*读取指定长度的数据*/
    {
        uvIntSave = uniIntDisable(); 
        if(UartPort[u8PortNo].u16RxTail == *pu16ReadEnd)/*接收FIFO中没有数据，则结束数据读取*/
        {
            uniIntRestore(uvIntSave);
            UartPort[u8PortNo].u8RxEventStatus = RECV_END_STATUS;
            break;
        }

        *(pu8RxData++) = UartPort[u8PortNo].pu8RxBuf[UartPort[u8PortNo].u16RxTail++];
        if(UartPort[u8PortNo].u16RxTail >= UartPort[u8PortNo].u16RxBufLen) /*接收FIFO发送指针指到FIFO末尾则将指针指向FIFO头*/
        {
            UartPort[u8PortNo].u16RxTail = 0;
        }
        uniIntRestore(uvIntSave);

        //g_stUartChanInfo[u8PortNo].stUartRxTxInfo.u32ReceivedOkBytes++;
    }

    UartPort[u8PortNo].u8InReading = NO;
	
    return u16Num;
}

/*******************************************************************************
* Function Name 	: DRV_UartSend
* Description		: 从串口的环形缓冲区中读取数据。
* Input 			: u16UartId: 串口ID
				  pu8TxBuf: 发送数据的缓冲区首地址。
				  u16Length: 要发送的数据字节长度
* Output			: None
* Return			: 正常返回u16Num :实际填到发送FIFO的字节数, 错误返回DRV_ERR1
* Author			:  
* Others			: None
********************************************************************************/
s32 DRV_UartSend(u16 u16UartId, u8 *pu8TxBuf, u16 u16Length)
{
    u8 u8PortNo = ID_TO_MINOR(u16UartId);
    UINTPTR uvIntSave;
    //u32 u32Ret = DRV_OK;
    u16 u16SendLen = 0;
    u16 u16PushLen = 0;
    u32 u32MaxRunTime = 0;

    /* 检验参数是否越界，越界返回错误 */
    if ((NULL == pu8TxBuf) || (0 == u16Length))
    {
        //ERR_TRACE;
        return DRV_ERR1;
    }

    if ((u16UartId >= UART0_ID) && (u16UartId < UART6_ID))
    {
        goto do_stm32_uart;
    }

	// TODO: 此处写 其他基于串口的通信	

do_stm32_uart:
	if(YES == UartPort[u8PortNo].u8DmaEnable)	// DMA方式接收数据
    {
        u16SendLen = DRV_DmaUartSend(u8PortNo, pu8TxBuf, u16Length);
		return u16SendLen;
    }
	
    /* 发送缓冲区未申请到内存 */
    if ((NULL == UartPort[u8PortNo].pu8TxBuf) || \
        (0 == UartPort[u8PortNo].u16TxBufLen) || \
        (UART_TXBUFF_MAX_SIZE < (u32)(UartPort[u8PortNo].u16TxBufLen)))
    {
        //ERR_TRACE;
        return DRV_ERR2;
    }

    /* 已经有任务在发送中 */
    uvIntSave = uniIntDisable(); 
    if (NO != UartPort[u8PortNo].u8InSending)
    {
        uniIntRestore(uvIntSave);
        //ERR_TRACE;
        return DRV_ERR3;
    }   
    UartPort[u8PortNo].u8InSending = YES; 

    //为了防止异常时出现while死循环，计算while循环最大执行次数，
    u32MaxRunTime = ((u16Length / UartPort[u8PortNo].u16TxBufLen) + 3);
    UartPort[u8PortNo].u16TxNeedLen = u16Length;
    while (UartPort[u8PortNo].u16TxNeedLen > 0)
    {
        //循环次数等于u32MaxRunTime，则认为异常退出循环
        if ((--u32MaxRunTime) == 0)
        {
            UartPort[u8PortNo].u8InSending = NO;
            uniIntRestore(uvIntSave);
            //ERR_TRACE;
            return DRV_ERR4;
        }

        /* 填充发送FIFO */
        u16SendLen = u16Length - UartPort[u8PortNo].u16TxNeedLen;
		
        u16PushLen = DRV_PushTxData(u8PortNo, pu8TxBuf + u16SendLen, UartPort[u8PortNo].u16TxNeedLen);

        /* u16Length填充完毕，则退出函数，待中断中将FIFO数据发送出去 */
        UartPort[u8PortNo].u16TxNeedLen -= u16PushLen;
        if (UartPort[u8PortNo].u16TxNeedLen == 0)
        {
            UartPort[u8PortNo].u8InSending = NO;
            uniIntRestore(uvIntSave);
            return u16Length;
        }
        //uniIntRestore(uvIntSave);
        /* 等待硬件发送数据，满足当前需要填充数据个数 */
		/*
        	u32Ret = VOS_SemaP((UartPort[u8PortNo].TxSemID),0x0);
		if (VOS_OK != u32Ret)
		{
			ERR_TRACE;
		    return DRV_ERR5;
		}
    		*/
        //uvIntSave = uniIntDisable(); 
    }

    uniIntRestore(uvIntSave);

	return u16Length;
}

/*******************************************************************************
* Function Name 	: DRV_Printf
* Description		: 基于串口的打印函数
* Input 			: None
* Output			: None
* Return			: None
* Author			:  
* Others			: None
********************************************************************************/
void DRV_Printf(const char *pFmt, ...)
{
    va_list argptr;
    
    //(void)VOS_SemaP(DebugSemId,0x0); 
    va_start(argptr, pFmt);			
	vsnprintf(g_ucPrintBuf, MAX_LINE_SIZE, pFmt, argptr); 		// FIXME!! - 换成安全函数库
    g_ucPrintBuf[MAX_LINE_SIZE-1] = 0;
     
    va_end(argptr);

    (void)DRV_UartSend(pstUartDevCfg->u32DebugPort,(u8 *)g_ucPrintBuf,strlen(g_ucPrintBuf));

    if (strlen(g_ucPrintBuf) == 0)
    {
        //(void)VOS_SemaV(DebugSemId);
        return;
    }

    if('\n' == g_ucPrintBuf[strlen(g_ucPrintBuf)-1])
    {
       g_ucPrintBuf[0] = '\r';   
       (void)DRV_UartSend(pstUartDevCfg->u32DebugPort,(u8 *)&g_ucPrintBuf[0],1);
    }

    //(void)VOS_SemaV(DebugSemId);
}

/*****************************************************************************
 函   数  名  : DRV_ExcUartSend
 功能描述  : 异常模式下,用于定位问题，查询方式打印指定的缓冲区
 输入参数  : 
           : pu8TxBuf :发送数据的缓冲区首地址。
           : u16Length 要发送的数据字节长度
 输出参数  : 无
 返   回  值  : 实际发送的字节数
*****************************************************************************/
u16 DRV_ExUartSend(u8 *pu8TxBuf, u16 u16Length )
{
    UINTPTR     uvIntSave = 0;
    u32  u32UartCr1Tmp;
    u8  u8PortNo = ID_TO_MINOR(pstUartDevCfg->u32DebugPort);
    u32 u32TimeOutCnt;

    if (pu8TxBuf == NULL)
    {
        return 0xffff;
    }

    uvIntSave = uniIntDisable();
    pstUsartRegCfg(u8PortNo)->USART_SR  &= (~USART_SR_TC);	// 传输完成状态位清零
    u32UartCr1Tmp = pstUsartRegCfg(u8PortNo)->USART_CR1;  	// 备份CR1_TCIE状态
    pstUsartRegCfg(u8PortNo)->USART_CR1 &= (~USART_CR1_TCIE);	// 传输完成中断标志位使能
    uniIntRestore(uvIntSave);

    while(u16Length--)
    {
        if ('\n' == *pu8TxBuf)  // 如果当前发的是'\n'，就人为在前面插入一个'\r'
        {
            pstUsartRegCfg(u8PortNo)->USART_DR = '\r';	// 插入一个'\r'
            u32TimeOutCnt = 100000;
            while (USART_SR_TC != (pstUsartRegCfg(u8PortNo)->USART_SR & USART_SR_TC))	// 确保传输结束
            {
                if((u32TimeOutCnt--) == 0) 
                {
                    return 0xffff;
                };
            }
        }

        pstUsartRegCfg(u8PortNo)->USART_DR = *(pu8TxBuf++);
        u32TimeOutCnt = 100000;
        while (USART_SR_TC != (pstUsartRegCfg(u8PortNo)->USART_SR & USART_SR_TC))	// 确保传输结束
        {
            if((u32TimeOutCnt--) == 0) 
            {
                return 0xffff;
            };
        }
    }
    uvIntSave = uniIntDisable();
    pstUsartRegCfg(u8PortNo)->USART_CR1 |= u32UartCr1Tmp & USART_CR1_TCIE;  // 恢复CR1_TCIE状态
    uniIntRestore(uvIntSave);
	
    return DRV_OK;
}

/*******************************************************************************
* Function Name  	: DRV_ExUartInit
* Description    	: 异常情况下或者在操作系统启动之前使的串口初始化，主要是用于调试，不依赖操作系统
* Input          	: None
* Output         	: None
* Return         	: None
* Author			: 
* Others			:None
********************************************************************************/
void DRV_ExUartInit(void)
{
    u8  u8PortNo = ID_TO_MINOR(pstUartDevCfg->u32DebugPort);
    
    DRV_RccBusPeriphClockCtl(pu32BusRst[u8PortNo], pu32UartPeriph[u8PortNo],1);
    DRV_RccBusPeriphClockCtl(pu32BusRst[u8PortNo], pu32UartPeriph[u8PortNo],0);
    DRV_RccBusPeriphClockCtl(pu32Bus[u8PortNo], pu32UartPeriph[u8PortNo],1);
	DRV_UartGpioCfg(u8PortNo);
    DRV_SetUartBaude(u8PortNo, pstUartDevCfg->u32DebugPortBaud); 
	pstUsartRegCfg(u8PortNo)->USART_CR1 |= 0x000C;              /* 使能发送和接收 */
	pstUsartRegCfg(u8PortNo)->USART_CR2 |= 0x0200;              /* 时钟的第二个边沿进行数据采集 */
	pstUsartRegCfg(u8PortNo)->USART_CR3 |= 0;
	pstUsartRegCfg(u8PortNo)->USART_CR1 |= 0x2000;              /* 使能UART1 */
	pstUsartRegCfg(u8PortNo)->USART_SR &= 0; 
}

/*******************************************************************************
* Function Name  	: DRV_ExcPrintf
* Description    	: 异常情况下或者在操作系统启动之前使用的串口打印，主要是用于调试，不依赖操作系统
* Input          	: None
* Output         	: None
* Return         	: None
* Author			: 
* Others			:None
********************************************************************************/
void DRV_ExPrintf(const char *pFmt, ...)
{
    va_list argptr;	
    
    va_start(argptr, pFmt);			
	vsnprintf(g_ucPrintBuf, MAX_LINE_SIZE - 1, pFmt, argptr);	// FIXME!! - 换成安全函数库
    g_ucPrintBuf[MAX_LINE_SIZE-1] = 0;     
    va_end(argptr);
    
    (void)DRV_ExUartSend((u8 *)g_ucPrintBuf,strlen(g_ucPrintBuf));
}

//加入以下代码,支持printf函数,而不需要选择use MicroLIB	  
#if 1
//#pragma import(__use_no_semihosting)             
//标准库需要的支持函数                 
struct __FILE 
{ 
	int handle; 
	/* Whatever you require here. If the only file you are using is */ 
	/* standard output using printf() for debugging, no file handling */ 
	/* is required. */ 
}; 
/* FILE is typedef’ d in stdio.h. */ 
FILE __stdout;       
//定义_sys_exit()以避免使用半主机模式  
void _sys_exit(int x) 
{ 
	x = x; 
} 

//重定义fputc函数 
int fputc(int ch, FILE *f)
{      
	u8  u8PortNo = ID_TO_MINOR(pstUartDevCfg->u32DebugPort);
	
	while((pstUsartRegCfg(u8PortNo)->USART_SR & 0X40)==0);//循环发送,直到发送完毕   
	pstUsartRegCfg(u8PortNo)->USART_DR = (u8) ch;      
	
	return ch;
}
#endif

TraceLevel g_tracelevel = tlAlways;

void SetTraceLevel(TraceLevel tracelevel)
{
	g_tracelevel = tracelevel;
}


//时间戳显示范围：0 ~ 4,294,967,295，单位为us
void hwprintf(TraceLevel tracelevel, const char* szFormat, ...)
{
	va_list pArgs;

	if(tracelevel <= g_tracelevel)
	{
		printf("%d:",OS_TS_GET()/168);
		va_start(pArgs, szFormat);

		vprintf(szFormat, pArgs);

		va_end(pArgs);
	}
}
#ifdef __cplusplus
}
#endif /* extern "C" */


