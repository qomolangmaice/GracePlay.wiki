/****************************************************************************
File name	: TimerDriver.c
Author		: m001602
Version		: V1.0	
Date		: 2018.04.17
Description	: 定时器驱动
Others		: 无
History		:
****************************************************************************/

#ifdef __cplusplus
extern "C" {
#endif

#include "typedef.h"
#include "Private.h"
#include "DevId.h"
#include "Private.h"

#include "RccBusPeriphDriver.h"
#include "TimerDriver.h"
#include "SysCfgDriver.h"
#include "DriverConfig.h"

#include "misc.h"
#include "stm32f4xx.h"
#include "stm32f4xx_tim.h"

#define GPTIMER_PORT_NUM	4		// 通用定时器为Timer2~Timer5

// 通用定时器
#define pstGpTimer(PortNo)						((TIM_TypeDef *)(APB1PERIPH_BASE + (PortNo) * 0x400))

/*******************************************************************************
* Function Name 	: DRV_TimerInit
* Description		: 通用定时器(General-purpose timer)初始化 - 通用定时器为Timer2~Timer5
* Input 			: u16GpTimerId: 通用定时器ID
					  u16TimerPeriod：自动重装值。
				  	  u16TimerPrescaler：时钟预分频数
				  	  定时器溢出时间计算方法:Tout = ((u16TimerPeriod + 1) * (u16TimerPrescaler + 1)) /Ft us.
				  	  Ft = 定时器工作频率,单位:Mhz
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
static s32 DRV_TimerInit(u8 u8PortNo, u16 u16TimerPeriod, u16 u16TimerPrescaler)
{
	u32 u32GpTimerRccPeriphBus[GPTIMER_PORT_NUM] = {RCC_APB1Periph_TIM2, RCC_APB1Periph_TIM3, RCC_APB1Periph_TIM4, RCC_APB1Periph_TIM5};
	u8 u8Timer_IRQChannel[GPTIMER_PORT_NUM] = {TIM2_IRQn, TIM3_IRQn, TIM4_IRQn, TIM5_IRQn};
	TIM_TimeBaseInitTypeDef TIM_TimeBaseInitStructure;

	if (u8PortNo > GPTIMER_PORT_NUM)
	{
		ERR_TRACE;
		return DRV_ERR1;
	}
	
	// Timer2~Timer5时钟总线均为RCC_APB1;
	DRV_RccBusPeriphClockCtl(RCC_APB1, u32GpTimerRccPeriphBus[u8PortNo], ENABLE);	//使能Timer时钟

  	TIM_TimeBaseInitStructure.TIM_Period = u16TimerPeriod - 1; 							//自动重装载值
	TIM_TimeBaseInitStructure.TIM_Prescaler = u16TimerPrescaler - 1;  					//定时器分频
	TIM_TimeBaseInitStructure.TIM_CounterMode = TIM_CounterMode_Up; 				//向上计数模式
	TIM_TimeBaseInitStructure.TIM_ClockDivision = TIM_CKD_DIV1; 
	
	TIM_TimeBaseInit(pstGpTimer(u8PortNo), &TIM_TimeBaseInitStructure);				//初始化Timer
	
	TIM_ITConfig(pstGpTimer(u8PortNo), TIM_IT_Update, ENABLE); 						//允许定时器更新中断
	TIM_Cmd(pstGpTimer(u8PortNo), ENABLE);	 										//使能定时器

	// 抢占优先级1, 子优先级3
	CreateInterrupt(u8Timer_IRQChannel[u8PortNo], 0x01, 0x03, 2);	// FIXME!! - 看优先级是否自定义

	return DRV_OK;
}

/*******************************************************************************
* Function Name 	: DRV_GpTimerInit
* Description		: 用户设置的所有通用定时器(General-purpose timer)初始化 - 通用定时器为Timer2~Timer5
* Input 			: 
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void DRV_GpTimerInit(void)
{
	u8 u8PortNo = 0;
	u32 i = 0;
	s32 s32Ret = 0;
	GPTIMER_ST *pstGpTimerTmp = NULL; 

	for (i = 0; i < pstGpTimerCfg->u8TimerNum; i++)
	{
		pstGpTimerTmp = (GPTIMER_ST *)pstGpTimerCfg->pstGpTimer + i;
		u8PortNo = ID_TO_MINOR(pstGpTimerTmp->u16GpTimerId);

		s32Ret = DRV_TimerInit(u8PortNo, pstGpTimerTmp->u16TimerPeriod, pstGpTimerTmp->u16TimerPrescaler);
		if (s32Ret < 0)
		{
			ERR_TRACE;
			return ;
		}
	}
}

/*******************************************************************************
* Function Name 	: DRV_GpTimerInit
* Description		: 通用定时器(General-purpose timer)初始化 - 通用定时器为Timer2~Timer5
* Input 			: u8PortNo: 通用定时器ID
* Output			: None
* Return			: None
* Author			: 
* Others			: None
********************************************************************************/
void GpTimer_Interrupt(u8 u8PortNo)
{
	GPTIMER_ST *pstGpTimerTmp = NULL; 
	u32 i = 0;

	// 进入UCOSIII的中断
	OSIntEnter(); 
	
#ifndef CONTROL_TYPE
	//GetTime_us(__FUNCTION__, __LINE__, COUNT_TIME_START);
	
	if(TIM_GetITStatus(pstGpTimer(u8PortNo), TIM_IT_Update) == SET) //溢出中断
	{
		for (i = 0; i < pstGpTimerCfg->u8TimerNum; i++)
		{
			pstGpTimerTmp = (GPTIMER_ST *)pstGpTimerCfg->pstGpTimer + i;
			if (u8PortNo != ID_TO_MINOR(pstGpTimerTmp->u16GpTimerId))
			{
				continue;
			}
			pstGpTimerTmp->pTimerFun(pstGpTimerTmp->pTimerPara);
			break;
		}
	}
	
	TIM_ClearITPendingBit(pstGpTimer(u8PortNo), TIM_IT_Update);  //清除中断标志位
#else
	// 这里后期增加实时性要求高的控制类定时器中断服务函数
#endif

	//GetTime_us(__FUNCTION__, __LINE__, COUNT_TIME_END);
	
	// 退出UCOSIII的中断
	OSIntExit();
}

//定时器2中断服务函数
void TIM2_IRQHandler(void)
{
	GpTimer_Interrupt(0);
}

//定时器3中断服务函数
void TIM3_IRQHandler(void)
{
	GpTimer_Interrupt(1);
}

//定时器4中断服务函数
void TIM4_IRQHandler(void)
{
	GpTimer_Interrupt(2);
}

//定时器5中断服务函数
void TIM5_IRQHandler(void)
{
	GpTimer_Interrupt(3);
}

#ifdef __cplusplus		
}
#endif /* extern "C" */

