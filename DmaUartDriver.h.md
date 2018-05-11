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

/**
 * @ingroup     Led驱动
 * @brief       初始化Led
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
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartRxInit(u8 u8PortNo, u8 *pu8RxBuf, u32 u32DmaBufSize);

/**
 * @ingroup     Led驱动
 * @brief       初始化Led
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
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartTxInit(u8 u8PortNo, u8 *pu8TxBuf, u32 u32DmaBufSize);

/**
 * @ingroup     Led驱动
 * @brief       初始化Led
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
DMA_UART_DRIVER_PUBLIC s32 DRV_DmaUartTx(u8 u8PortNo, u8 *pu8TxBuf, u16 u16TxLen);

#ifdef __cplusplus
}
#endif /* extern "C" */

#endif /*end of  __DMA_UART_DRIVER_H__*/


