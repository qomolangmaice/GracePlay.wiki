#ifdef __cplusplus
extern "C" {
#endif

#include "Private.h"
#include "UartDriver.h"

#include "os.h"
#include "os_cfg.h"
#include "includes.h"
#include "os_app_hooks.h"

#include "TaskFramework.h"
#include "board.h"

#include "TaskMaster.h"
#include "TaskEthernet.h"
#include "TaskSCI.h"

#include "lwip_comm.h" 

//UCOSIII中以下优先级用户程序不能使用，
//当前RTOS这些优先级分配给了UCOSIII的5个系统内部任务
//优先级0：中断服务服务管理任务 OS_IntQTask()
//优先级1：时钟节拍任务 OS_TickTask()
//优先级2：定时任务 OS_TmrTask()
//优先级OS_CFG_PRIO_MAX-2：统计任务 OS_StatTask()
//优先级OS_CFG_PRIO_MAX-1：空闲任务 OS_IdleTask()

#define START_TASK_PRIO			50				// 任务优先级
#define START_STACK_SIZE 		512			// 任务堆栈大小	
OS_TCB  StartTaskTCB;							// 任务控制块
CPU_STK START_TASK_STK[START_STACK_SIZE];		// 任务堆栈	
static void start_task(void *p_arg);			// 任务函数

void os_start(void)
{
	OS_ERR err;
	CPU_SR_ALLOC();
	
	OSInit(&err);		//初始化UCOSIII

	OS_CRITICAL_ENTER();//进入临界区

	//创建开始任务
	OSTaskCreate((OS_TCB	* )&StartTaskTCB,								//任务控制块
				 (CPU_CHAR	* )"Start task",								//任务名字
				 (OS_TASK_PTR )start_task,									//任务函数
				 (void		* )0,											//传递给任务函数的参数
				 (OS_PRIO	  )START_TASK_PRIO, 							//任务优先级
				 (CPU_STK	* )&START_TASK_STK[0],							//任务堆栈基地址
				 (CPU_STK_SIZE)START_STACK_SIZE/10,							//任务堆栈深度限位
				 (CPU_STK_SIZE)START_STACK_SIZE,							//任务堆栈大小
				 (OS_MSG_QTY  )0,											//任务内部消息队列能够接收的最大消息数目,为0时禁止接收消息
				 (OS_TICK	  )0,											//当使能时间片轮转时的时间片长度，为0时为默认长度，
				 (void		* )0,											//用户补充的存储区
				 (OS_OPT	  )OS_OPT_TASK_STK_CHK | OS_OPT_TASK_STK_CLR, 	//任务选项
				 (OS_ERR	* )&err);										//存放该函数错误时的返回值

	OS_CRITICAL_EXIT(); 	//退出临界区	 

	OSStart(&err);			//开启UCOSIII

	while(1);
}

//开始任务函数
static void start_task(void *p_arg)
{
	OS_ERR err;
	TIMER_INFO_CFG_ST *pstTimerCfgTmp = NULL;
	TASK_INFO_CFG_ST *pstTaskCfgTmp = NULL;
	u32 i = 0;
	
	CPU_SR_ALLOC();
	p_arg = p_arg;
	
	//DEBUG_TRACE;
	
	CPU_Init();
	
#if OS_CFG_STAT_TASK_EN > 0u
   OSStatTaskCPUUsageInit(&err);  	//统计任务                
#endif
	
#ifdef CPU_CFG_INT_DIS_MEAS_EN		//如果使能了测量中断关闭时间
    CPU_IntDisMeasMaxCurReset();	
#endif

#if	OS_CFG_SCHED_ROUND_ROBIN_EN  	//当使用时间片轮转的时候
	 //使能时间片轮转调度功能,时间片长度为1个系统时钟节拍，既1*5=5ms
	OSSchedRoundRobinCfg(DEF_ENABLED, 1, &err);  
#endif		

	OSQCreate ((OS_Q*		)&MasterRxDataMsgQ, 
				(CPU_CHAR*	)"MasterRXMsg", 
				(OS_MSG_QTY )MAX_MasterRX_MSG_NUM,	
				(OS_ERR*	)&err);

#if 0
	OSQCreate ((OS_Q*		)&EthernetTxDataMsgQ,	//消息队列
				(CPU_CHAR*	)"EthernetTxMsg",		//消息队列名称
				(OS_MSG_QTY )MAX_ETHERNET_TXMSGNUM, //消息队列长度，这里设置为1
				(OS_ERR*	)&err); 	//错误码
#endif
	OSQCreate ((OS_Q*		)&EthernetRxDataMsgQ,	//消息队列
				(CPU_CHAR*	)"EthernetRxMsg",		//消息队列名称
				(OS_MSG_QTY )MAX_ETHERNET_RXMSGNUM, //消息队列长度，这里设置为1
				(OS_ERR*	)&err); 

	#if 1
	if(lwip_comm_init())	//lwip初始化 tcpip|DHCP
	{
		printf("Lwip Init failed!\n\r"); 		//lwip初始化失败
		//delay_ms(1000);
	}
	else
	{
		printf("Lwip Init Success!\n\r"); 		//lwip初始化成功
	}
	#endif
	
	#if 0	
	while(tcp_client_init()) 									//3?ê??ˉtcp_client(′′?¨tcp_client??3ì)
	{
		Trace("TCP Client failed!!\n\r"); //tcp?í?§??′′?¨ê§°ü
		//delay_ms(500);
 		//	delay_ms(500);
	}
	#endif

	//创建并开启所有定时器
	for (i = 0; i < pstTimerTableCfg->u16TimerNum; i++)
	{
		pstTimerCfgTmp = (TIMER_INFO_CFG_ST *)(pstTimerTableCfg->pstTimerInfoCfg) + i;
		OSTmrCreate((OS_TMR		*)(pstTimerCfgTmp->pstTimer),					//定时器                	
					(CPU_CHAR	*)(pstTimerCfgTmp->pu8TimerName),				//定时器名字
                	(OS_TICK	 )(pstTimerCfgTmp->u32InitDelay),				//初始化延时时间
                	(OS_TICK	 )(pstTimerCfgTmp->u32Period),          		//定时器运行周期
                	(OS_OPT		 )(pstTimerCfgTmp->u16PeriodMode), 				//周期模式
                	(OS_TMR_CALLBACK_PTR)(pstTimerCfgTmp->pTimerCallbackFunc),	//定时器回调函数
                	(pstTimerCfgTmp->pTimerCallbackArg),						//参数
                	(OS_ERR	    *)(pstTimerCfgTmp->pTimerErr));					//返回的错误码	

		//开启定时器
        OSTmrStart((OS_TMR *)(pstTimerCfgTmp->pstTimer), (OS_ERR *)(pstTimerCfgTmp->pTimerErr));	
    }

	OS_CRITICAL_ENTER();	//进入临界区

	// 初始化所有任务
	for (i = 0; i < pstTaskTableCfg->u16TaskNum; i++)
	{
		pstTaskCfgTmp = (TASK_INFO_CFG_ST *)(pstTaskTableCfg->pstTaskInfoCfg) + i;
		
		OSTaskCreate((OS_TCB 	* )(pstTaskCfgTmp->pstTaskTcb),		
				 	 (CPU_CHAR	* )(pstTaskCfgTmp->pstTaskName), 		
                 	 (OS_TASK_PTR )(pstTaskCfgTmp->pstTask), 			
                 	 (pstTaskCfgTmp->p_arg),					
                 	 (OS_PRIO	  )(pstTaskCfgTmp->u8TaskPrio),     
                 	 (CPU_STK   * )(pstTaskCfgTmp->pstStackBase),	
                 	 (CPU_STK_SIZE)(pstTaskCfgTmp->u32StackLimit),	
                 	 (CPU_STK_SIZE)(pstTaskCfgTmp->u32StackSize),		
                 	 (OS_MSG_QTY  )(pstTaskCfgTmp->u16MsgsSize),					
                 	 (OS_TICK	  )(pstTaskCfgTmp->u32TimeQuanta),					
                 	 (pstTaskCfgTmp->p_ext),					
                 	 (OS_OPT      )(pstTaskCfgTmp->u16Option),
                 	 (OS_ERR 	* )(pstTaskCfgTmp->p_err)
                 	);
	}
	
	OS_TaskSuspend((OS_TCB*)&StartTaskTCB,&err);		//挂起开始任务			 
	OS_CRITICAL_EXIT();		//进入临界区
}

#ifdef __cplusplus
}
#endif /* extern "C" */


