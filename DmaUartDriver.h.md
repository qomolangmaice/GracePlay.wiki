/****************************************************************************
File name	: DmaUartDriver.c
Author		: m001602
Version		: V1.0	
Date		: 2018.04.04
Description	: 串口的DMA驱动
Others		: 无
History		:
****************************************************************************/

#ifndef __DMA_UART_DRIVER_H__
#define __DMA_UART_DRIVER_H__

#ifdef __cplusplus
extern "C" {
#endif

#ifdef DMA_UART_DRIVER_C
#define DMA_UART_DRIVER_PUBLIC
#define DMA_UART_DRIVER_CONST
#else
#define DMA_UART_DRIVER_PUBLIC extern
#define DMA_UART_DRIVER_CONST  const
#endif

#include "typedef.h"
#include "Private.h"
#include "os.h"

#include "stm32f4xx.h"

// 串口的DMA缓冲区大小
#define 	UART_DMA_BUF_SIZE			1024

// 串口的DMA缓冲区保留大小，为了解决缓冲区接近满的情况下，
// 将DMA内存接收地址从尾部(UART_DMA_BUF_SIZE - UART_DMA_RESERVED_SIZE)改到头部(0), 避免下次接收丢帧
#define		UART_DMA_RESERVED_SIZE		100

typedef struct
{
	DMA_Stream_TypeDef *pstDmaStream;		// DMA数据流
	u32 u32DmaCh;							// DMA通道
} DMA_CFG_ST;

typedef enum
{
	SET_UART_DMA_RX_EVENT,
	SET_UART_DMA_TX_BUFF_LEN,
	SET_UART_DMA_RX_BUFF_LEN
} UART_DMA_CMD;

/**
 * @ingroup     串口DMA驱动
 * @brief       初始化串口DMA接收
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
 * @param [IN]  u8PortNo: 串口号(0~5)
 				pu8RxBuf: 接收缓冲区
 				u32DmaBufSize: DMA缓冲区大小
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-05-11
 */
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartRxInit(u8 u8PortNo, u8 *pu8RxBuf, u32 u32DmaBufSize);

/**
 * @ingroup     串口DMA驱动
 * @brief       初始化串口DMA发送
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
 * @param [IN]  u8PortNo: 串口号(0~5)
 				pu8TxBuf: 发送缓冲区
 				u32DmaBufSize: DMA缓冲区大小
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-05-11
 */
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartTxInit(u8 u8PortNo, u8 *pu8TxBuf, u32 u32DmaBufSize);

/**
 * @ingroup     串口DMA驱动
 * @brief       串口DMA发送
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
 * @param [IN]  u8PortNo: 串口号(0~5)
 				pu8TxBuf: 发送缓冲区指针
 				u16TxLen: 发送长度
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-05-11
 */
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartSend(u8 u8PortNo, u8 *pu8TxBuf, u16 u16Length);


/**
 * @ingroup     串口DMA驱动
 * @brief       串口DMA接收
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
 * @param [IN]  u8PortNo: 串口号(0~5)
 				pu8RxBuf: 接收缓冲区指针
 				u16RxLen: 接收长度
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-05-11
 */
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartRx(u8 u8PortNo, u8 *pu8RxBuf, u16 u16RxLen);

/**
 * @ingroup     串口DMA驱动
 * @brief       串口DMA设置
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
 * @param [IN]  u8PortNo: 串口号(0~5)
 				pu32Arg: 事件标志指针
 				pstEventFlagsGrp: 事件标志组指针
 * @param [OUT] 无
 * @retval  无
 * @author  
 * @date 2018-05-11
 */
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartCtl(u8 u8PortNo, u8 u8Cmd, u32 *pu32Arg, OS_FLAG_GRP *pstEventFlagsGrp);

/**
 * @ingroup     串口DMA驱动
 * @brief       串口DMA中断服务函数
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
 * @retval  无
 * @author  
 * @date 2018-05-11
 */
DMA_UART_DRIVER_PUBLIC void UsartDmaInterrupt(u8 u8PortNo);


#ifdef __cplusplus
}
#endif /* extern "C" */

#endif /*end of  __DMA_UART_DRIVER_H__*/


