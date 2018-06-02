/****************************************************************************
File name	: UartDriver.h
Author		: m001602
Version		: V1.0	
Date		: 2018.04.12
Description	: 串口驱动头文件
Others		: 无
History		:
****************************************************************************/

#ifndef __UARTDRIVER_H__
#define __UARTDRIVER_H__
#ifdef __cplusplus
extern "C" {
#endif

#ifdef UARTDRIVER_C
#define UARTDRIVER_PUBLIC
#define UARTDRIVER_CONST
#else
#define UARTDRIVER_PUBLIC extern
#define UARTDRIVER_CONST  const
#endif

#include "typedef.h"
#include "Private.h"
#include "os.h"

/*串口初始化的配置定义如下:*/  
/********************USART Word Length***********************/
#define UART_WordLength_8b                  0     

/********************USART Stop Bits ***********************/
#define UART_StopBits_1                     0
#define UART_StopBits_2                     2

/********************USART Parity ***********************/
#define PARITY_NONE                       5  
#define PARITY_ODD                        0
#define PARITY_EVEN                       1
#define PARITY_MARK                       2   /* 强制为 1*/
#define PARITY_SPACE                      3   /* 强制为 0 */ 

#define 	USED		1
#define 	NOT_USED	0

typedef struct
{
	u32  u32BaudRate;        /* 波特率，取值9600、115200等*/
	u8   u8WordLength;       /* 数据位的长度,*/
	u8   u8StopBits;         /* 停止位的长度,0:一位停止位；2:两位停止位；*/
	u8   u8Parity;			 /* 奇偶校验位 */
} UART_CFG ;

#define     UART_RXBUFF_DEFAULT_SIZE    ((u32)256)
#define     UART_TXBUFF_DEFAULT_SIZE    ((u32)256)
#define     UART_RXBUFF_MAX_SIZE        ((u32)1024)
#define     UART_TXBUFF_MAX_SIZE        ((u32)4096)

#define     UART_PORT_NUM               ((u32)6)         /*与DevId.h中UART_NUM保持一致*/

enum UartCmdId{
    SET_UART_RECV_EVENT    = 0x00,
    SET_UART_PARITY_MODE   = 0x01,
    SET_UART_BAUDRATE      = 0x02,
    SET_UART_9BITS_RECV    = 0x03,
    SET_UART_HW_FLOW_MODE  = 0x04,
    SET_UART_SEND_BUFF_LEN = 0x05,  
    CLR_UART_CHAN_INFO,
    SET_UART_RECV_BUFF_LEN,
    SET_UART_DMA_MODE,
    SET_UART_STOPBITS,
	SET_UART_CUT_FRAME,
	SET_UART_ON_OFF,
	SET_UART_RX_ERR_DATA_ON_OFF,
    UART_CMD_NUM  
};

typedef enum 
{
	INT_MODE,				// 中断模式: 串口的每个字节的接收与发送都会产生中断
	IDLE_DMA_MODE,			// "串口空闲中断 + DMA"模式: 串口每帧数据接收完成后会产生中断
	POLLING_MODE			// 轮询模式: 任务轮询读取DMA缓冲区中的数据
} UART_COMM_MODE_E;			// 串口通信模式

typedef struct
{
	u8  *pu8TxBuf;							/* 发送环形缓冲区	   	*/
    u16  u16TxBufLen;						/* 发送环形缓冲区长度	*/

	u8  *pu8RxBuf;							/* 发送环形缓冲区	   	*/
    u16  u16RxBufLen;						/* 发送环形缓冲区长度	*/
} UART_BUF_ST;

/**
 * @ingroup     串口驱动
 * @brief       初始化串口
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  u16UartId -- 串口ID; 
 			  pstUartCfg -- 串口配置信息, UART的波特率、停止位、奇偶校验位和字长
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC s32 DRV_UartInit(u16 u16UartId, UART_CFG* pstUartCfg);

/**
 * @ingroup     串口驱动
 * @brief       通过命令字控制串口的工作特性
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  u16UartId: 串口ID
			  u8Cmd: 设置串口的命令字
			  pu32Arg: 外部传参
			  pstEventFlagsGrp: 事件标志组指针
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC s32 DRV_UartCtl( u16 u16UartId, u8 u8Cmd, u32 *pu32Arg, OS_FLAG_GRP *pstEventFlagsGrp);

/**
 * @ingroup     串口驱动
 * @brief       从串口的环形缓冲区中读取数据
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  u16UartId: 串口ID
			  pRxBuf: 接收数据的缓冲区首地址。
			  u16Length: 要读取的数据字节长度
 * @param [OUT] 无
 * @retval  	  正常返回u16Num :实际从FIFO中读取的字节数, 错误返回DRV_ERR1
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC s32 DRV_UartRead(u16 u16UartId,u8 *pu8RxBuf,u16 u16Length);

/**
 * @ingroup     串口驱动
 * @brief       往串口的环形缓冲区中填充数据，来发送数据
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  u16UartId: 串口ID
			  pu8TxBuf: 发送数据的缓冲区首地址
			  u16Length: 要发送的数据字节长度
 * @param [OUT] 无
 * @retval  	  正常返回u16Num :实际填到发送FIFO的字节数, 错误返回DRV_ERR1
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC s32 DRV_UartSend(u16 u16UartId,u8 *pu8TxBuf, u16 u16Length);

/**
 * @ingroup     串口驱动
 * @brief       基于串口的打印函数
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC void DRV_Printf(const char *pFmt, ...);

/**
 * @ingroup     串口驱动
 * @brief       串口断帧
 *
 * @details 
 * @par 描述：【应用场景】在1ms定时器中运行
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC void DRV_UartCutTimer(void *pArg);

/**
 * @ingroup     串口驱动
 * @brief       异常情况下或者在操作系统启动之前使的串口数据发送，主要是用于调试，不依赖操作系统
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC u16 DRV_ExUartSend(u8 *pu8TxBuf, u16 u16Length);

/**
 * @ingroup     串口驱动
 * @brief       异常情况下或者在操作系统启动之前使的串口初始化，主要是用于调试，不依赖操作系统
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC void DRV_ExPrintf(const char *pFmt, ...);

/**
 * @ingroup     串口驱动
 * @brief       异常情况下或者在操作系统启动之前使的串口初始化，主要是用于调试，不依赖操作系统
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC void DRV_ExUartInit(void);

/**
 * @ingroup     串口驱动
 * @brief       设置打印等级
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  tracelevel - 打印等级
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC void SetTraceLevel(TraceLevel tracelevel);

/**
 * @ingroup     串口驱动
 * @brief       可设置打印等级的打印函数
 *
 * @details 
 * @par 描述：【应用场景】
 *            
 * @attention 
 *             【注意事项】无
 *             【依赖关系说明】无
 *             【时序说明】无
 *             【兼容性】无
 *             【扩展性】无
 * @param [IN]  tracelevel - 打印等级； szFormat: 打印的可变参数
 * @param [OUT] 无
 * @retval  	  无
 * @author  
 * @date 2018-04-12
 */
UARTDRIVER_PUBLIC void hwprintf(TraceLevel tracelevel, const char* szFormat, ...);

#ifdef __cplusplus
}
#endif /* extern "C" */

#endif /*end of  __UARTDRIVER_H__*/

