#ifndef __TASK_UART_H__
#define __TASK_UART_H__

//#define UART_DMA_TX	

/**
 * @ingroup		UartTask
 * @brief       	UART测试用例
 *
 * @details 
 * @par 描述：  
 *            
 * @attention 
 * @param [IN]  无
 * @param [OUT] 无
 * @retval  	无
 * @author  
 * @date 2017-02-06 16:16
 */
void TaskUart(void *p_data);

/**
 * @ingroup		TaskDmaUart1
 * @brief       DMA UART1测试用例
 *
 * @details 
 * @par 描述：  
 *            
 * @attention 
 * @param [IN]  无
 * @param [OUT] 无
 * @retval  	无
 * @author  
 * @date 2017-02-06 16:16
 */
void TaskDmaUart1(void *p_data);

/**
 * @ingroup		TaskDmaUart5
 * @brief       DMA UART5测试用例
 *
 * @details 
 * @par 描述：  
 *            
 * @attention 
 * @param [IN]  无
 * @param [OUT] 无
 * @retval  	无
 * @author  
 * @date 2017-02-06 16:16
 */
void TaskDmaUart5(void *p_data);


#endif

