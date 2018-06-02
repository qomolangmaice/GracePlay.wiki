/****************************************************************************
File name	: HopSunU1.c
Author		: m001602
Version		: V1.0	
Date		: 2018.04.04
Description	: HopeSunU1单板的任务配置表
Others		: 无
History		:
****************************************************************************/

#ifdef __cplusplus
extern "C" {
#endif

//#include "config.h"

#include "console.h"
#include "Private.h"
#include "board.h"
#include "usrtimer.h"

#include "includes.h"
#include "os_app_hooks.h"
#include "os_cfg_app.h"
#include "lib_def.h"

#include "UartDriver.h"
#include "Rx8025Driver.h"
#include "DmaUartDriver.h"

#include "TaskMaster.h"
#include "TaskInitUser.h"
#include "TaskSlave485.h"
#include "TaskMaster485.h"
#include "TaskPLC.h"
#include "TaskPtp.h"
#include "TaskEthernet.h"
#include "TaskUsb.h"
#include "TaskCAN.h"
#include "TaskSCI.h"
#include "TaskCheckUsage.h"
#include "TaskUart.h"
#include "TaskShell.h"
#include "TaskLedStatusDisplay.h"
#include "TaskDebug.h"
#include "TaskPIDProc.h"

#define TASK_MAX_SIZE	128
#define DEBUGTASK

//UCOSIII中以下优先级用户程序不能使用，
//当前RTOS这些优先级分配给了UCOSIII的5个系统内部任务
//优先级0：中断服务服务管理任务 OS_IntQTask()
//优先级1：时钟节拍任务 OS_TickTask()
//优先级2：定时任务 OS_TmrTask()
//优先级OS_CFG_PRIO_MAX-2：统计任务 OS_StatTask()
//优先级OS_CFG_PRIO_MAX-1：空闲任务 OS_IdleTask()

/*
 * 注意:
 *		请根据实际情况合理定义任务堆栈的大小，系统崩溃一般是栈溢出导致的!!!
 */
#ifndef SHELL
#if 0
//=========================================================================================================
#define INIT_USER_TASK_PRIO							3		//任务优先级
#define INIT_USER_TASK_SIZE 						96		//任务堆栈大小	
OS_TCB 	InitUserTaskTCB;									//任务控制块
CPU_STK InitUserTaskStack[INIT_USER_TASK_SIZE];				//任务堆栈	
#endif

#if 0
//=========================================================================================================
#define TIMER_TASK_PRIO								4		//任务优先级
#define TIMER_TASK_SIZE 							256		//任务堆栈大小	
OS_TCB 	TimerTaskTCB;										//任务控制块
CPU_STK TimerTaskStack[TIMER_TASK_SIZE];					//任务堆栈	
#endif

//=========================================================================================================
#if 0
#define TCPIP_THREAD_PRIO							5		//任务优先级
#define TCPIP_THREAD_STACK_SIZE 					1024	//任务堆栈大小	
OS_TCB 	TimerTaskTCB;										//任务控制块
CPU_STK TimerTaskStack[TIMER_TASK_SIZE];					//任务堆栈	

//=========================================================================================================
#define LWIP_DHCP_TASK_PRIO							6		//任务优先级
#define LWIP_DHCP_TASK_SIZE 						128		//任务堆栈大小	
OS_TCB 	LwipDhcpTaskTCB;									//任务控制块
CPU_STK LwipDhcpTaskStack[LWIP_DHCP_TASK_SIZE];				//任务堆栈	
#endif

//=========================================================================================================
#define ETH_MAC_TASK_PRIO							6		//任务优先级
#define ETH_MAC_TASK_SIZE 							512		//任务堆栈大小
OS_TCB 	EthMacTaskTCB;										//任务控制块
CPU_STK ETHMacTaskStack[ETH_MAC_TASK_SIZE];					//任务堆栈	

//=========================================================================================================
#define ETH_CLIENT_TASK_PRIO						7		//任务优先级
#define ETH_CLIENT_TASK_SIZE 						1024	//任务堆栈大小	
OS_TCB 	EthClientTaskTCB;									//任务控制块
CPU_STK EthClientTaskStack[ETH_CLIENT_TASK_SIZE];			//任务堆栈	

//=========================================================================================================
#define SCI_TASK_PRIO								8		//任务优先级
#define SCI_TASK_SIZE 								256		//任务堆栈大小	
OS_TCB 	SCITaskTCB;											//任务控制块
CPU_STK SCITaskStack[SCI_TASK_SIZE];						//任务堆栈	

//=========================================================================================================
#define PTP_TASK_PRIO								9		//任务优先级
#define PTP_TASK_SIZE 								512		//任务堆栈大小	
OS_TCB 	PTPTaskTCB;											//任务控制块
CPU_STK PTPTaskStack[PTP_TASK_SIZE];						//任务堆栈	

//=========================================================================================================
#ifndef MASTER_485
#define SLAVE485_TASK_PRIO							10		//任务优先级
#define SLAVE485_TASK_SIZE 							256		//任务堆栈大小	
OS_TCB 	Slave485TaskTCB;									//任务控制块
CPU_STK Slave485TaskStack[SLAVE485_TASK_SIZE];				//任务堆栈	
#else
#define MASTER_485_RX_TASK_PRIO						10		//任务优先级
#define MASTER_485_RX_TASK_SIZE 					256		//任务堆栈大小	
OS_TCB 	Master485RxTaskTCB;									//任务控制块
CPU_STK Master485RxStack[MASTER_485_RX_TASK_SIZE];			//任务堆栈	
#endif

//=========================================================================================================
#define MASTER_TASK_PRIO							11		//任务优先级
#define MASTER_TASK_SIZE 							256		//任务堆栈大小	
OS_TCB 	MasterTaskTCB;										//任务控制块
CPU_STK MasterTaskStack[MASTER_TASK_SIZE];					//任务堆栈	

//=========================================================================================================
#define SERVER_TASK_PRIO							12		//任务优先级
#define SERVER_TASK_SIZE 							256		//任务堆栈大小	
OS_TCB 	ServerTaskTCB;										//任务控制块
CPU_STK ServerTaskStack[SERVER_TASK_SIZE];					//任务堆栈	

//=========================================================================================================
#define USB_TASK_PRIO								13		//任务优先级
#define USB_TASK_SIZE 								256		//任务堆栈大小	
OS_TCB 	USBTaskTCB;											//任务控制块			
CPU_STK USBTaskStack[USB_TASK_SIZE];						//任务堆栈	

//=========================================================================================================
#define CAN_TASK_PRIO								14		//任务优先级
#define CAN_TASK_SIZE 								128		//任务堆栈大小	
OS_TCB 	CANTaskTCB;											//任务控制块
CPU_STK CANTaskStack[CAN_TASK_SIZE];						//任务堆栈	

//=========================================================================================================
#if ETHERNET_TCP_SERVER > 0
#define WEB_TASK_PRIO           					15		//任务优先级
#define WEB_TASK_SIZE           					128		//任务堆栈大小	
OS_TCB  WEBTaskTCB;											//任务控制块
CPU_STK	WEBTaskStack[WEB_TASK_SIZE];						//任务堆栈	
#endif

//=========================================================================================================
#ifdef  MASTER_485
#define MASTER_485_TX_TASK_PRIO						16		//任务优先级
#define MASTER_485_TX_TASK_SIZE 					128		//任务堆栈大小	
OS_TCB 	Master485TxTaskTCB;									//任务控制块
CPU_STK Master485TxStack[MASTER_485_TX_TASK_SIZE];			//任务堆栈	
#endif

//=========================================================================================================
#ifdef TASK_LED_STATUS_DISPLAY
#define LED_STATUS_DISPLAY_TASK_PRIO           		17		//任务优先级
#define LED_STATUS_DISPLAY_TASK_SIZE           		256		//任务堆栈大小	
OS_TCB  LedStatusDisplayTaskTCB;							//任务控制块
CPU_STK	LedStatusDisplayTaskStack[LED_STATUS_DISPLAY_TASK_SIZE];		//任务堆栈	
#endif

//=========================================================================================================
#ifdef DEBUGTASK
#define DEBUG_TASK_PRIO           					18		//任务优先级
#define DEBUG_TASK_SIZE           					256		//任务堆栈大小	
OS_TCB  DEBUGTaskTCB;										//任务控制块
CPU_STK	DEBUGTaskStack[DEBUG_TASK_SIZE];					//任务堆栈	
#endif

//=========================================================================================================
//PID Proc
#define PIDProc_TASK_PRIO           				19		//任务优先级
#define PIDProc_TASK_SIZE           				256		//任务堆栈大小	
OS_TCB  PIDProcTaskTCB;										//任务控制块
CPU_STK	PIDProcTaskStack[PIDProc_TASK_SIZE];				//任务堆栈	

//=========================================================================================================
#define TEST_DMA_POLLING_MODE 1
#ifdef  TEST_DMA_POLLING_MODE
//#define DMA_UART1_TX_TASK_PRIO           			3		//任务优先级
#define DMA_UART1_TX_TASK_PRIO           			20		//任务优先级
#define DMA_UART1_TX_TASK_SIZE           			256		//任务堆栈大小	
OS_TCB  DmaUart1TxTaskTCB;										//任务控制块
CPU_STK	DmaUart1TxTaskStack[DMA_UART1_TX_TASK_SIZE];			//任务堆栈	
#endif

//=========================================================================================================
#ifdef  TEST_DMA_POLLING_MODE
#define DMA_UART1_RX_TASK_PRIO           			4		//任务优先级
#define DMA_UART1_RX_TASK_PRIO           			21		//任务优先级
#define DMA_UART1_RX_TASK_SIZE           			256		//任务堆栈大小	
OS_TCB  DmaUart1RxTaskTCB;									//任务控制块
CPU_STK	DmaUart1RxTaskStack[DMA_UART1_RX_TASK_SIZE];		//任务堆栈	
#endif

//=========================================================================================================
//#define TEST_DMA_IDLE_MODE 1
#ifdef  TEST_DMA_IDLE_MODE
#define DMA_UART1_TASK_PRIO           				22		//任务优先级
#define DMA_UART1_TASK_SIZE           				256		//任务堆栈大小	
OS_TCB  DmaUart1TaskTCB;									//任务控制块
CPU_STK	DmaUart1TaskStack[DMA_UART1_TASK_SIZE];				//任务堆栈	
#endif

//=========================================================================================================
#define DMA_UART5_TASK 1
#ifdef  DMA_UART5_TASK
#define DMA_UART5_TASK_PRIO           				23		//任务优先级
#define DMA_UART5_TASK_SIZE           				256		//任务堆栈大小	
OS_TCB  DmaUart5TaskTCB;									//任务控制块
CPU_STK	DmaUart5TaskStack[DMA_UART5_TASK_SIZE];				//任务堆栈	
#endif

#if 0
//=========================================================================================================
#define PLC_FSM_TASK_PRIO							5		//任务优先级
#define PLC_FSM_STK_SIZE 							256		//任务堆栈大小	
OS_TCB 	PlcFsmTaskTCB;										//任务控制块
CPU_STK PLC_FSM_TASK_STK[PLC_FSM_STK_SIZE];					//任务堆栈	

//=========================================================================================================
#define PLC_RX_TASK_PRIO							6		//任务优先级
#define PLC_RX_STK_SIZE 							256		//任务堆栈大小	
OS_TCB 	PLCRxDataTaskTCB;									//任务控制块
CPU_STK PLC_RX_TASK_STK[PLC_RX_STK_SIZE];					//任务堆栈	

//=========================================================================================================
#define PLC_TX_TASK_PRIO							7		//任务优先级
#define PLC_TX_STK_SIZE 							256		//任务堆栈大小	
OS_TCB 	PLCTxDataTaskTCB;									//任务控制块
CPU_STK PLC_TX_TASK_STK[PLC_TX_STK_SIZE];					//任务堆栈	

#endif

#else
//=========================================================================================================
#define SHELL_TASK_PRIO								3		//任务优先级
#define SHELL_STK_SIZE 								256		//任务堆栈大小	- 任务栈不能太小(128字节就小了)，否则输入Enter容易死机.
OS_TCB  ShellTaskTCB;										//任务控制块
CPU_STK SHELL_TASK_STK[SHELL_STK_SIZE];						//任务堆栈	
#endif	

//======================== Check Usage task ======================
//#define TASK_CHECK	1
#ifdef 	TASK_CHECK
#define CHECK_USEAGE_TASK_PRIO						30		//任务优先级
#define CHECK_USEAGE_STK_SIZE 						512		//任务堆栈大小	
OS_TCB 	CheckUsageTaskTCB;									//任务控制块
CPU_STK CHECK_USAGE_TASK_STK[CHECK_USEAGE_STK_SIZE];		//任务堆栈	
#endif

const TASK_INFO_CFG_ST stTaskTable[] = 
{
#ifndef SHELL
	//{INIT_USER_TASK_PRIO, 		"Init User task", 	TaskInitUser, 	&InitUserTaskTCB, 	NULL, &InitUserTaskStack[0], 	INIT_USER_TASK_SIZE/10, 	INIT_USER_TASK_SIZE, 	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	//{TIMER_TASK_PRIO, 			"Timer task", 		TaskUsrTimer, 	&TimerTaskTCB, 		NULL, &TimerTaskStack[0], 		TIMER_TASK_SIZE/10, 		TIMER_TASK_SIZE, 		0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
/*
	{ETH_MAC_TASK_PRIO,			"Eth Mac task",		TaskEthMac,		&EthMacTaskTCB,		NULL, &ETHMacTaskStack[0],		ETH_MAC_TASK_SIZE/10,		ETH_MAC_TASK_SIZE,		0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	{ETH_CLIENT_TASK_PRIO,		"Eth Client task",	TaskEthernet, 	&EthClientTaskTCB, 	NULL, &EthClientTaskStack[0],	ETH_CLIENT_TASK_SIZE/10,	ETH_CLIENT_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	{SCI_TASK_PRIO, 			"SCI task", 		TaskSCI, 		&SCITaskTCB, 		NULL, &SCITaskStack[0],			SCI_TASK_SIZE/10,			SCI_TASK_SIZE,			0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},

	//{PTP_TASK_PRIO, 			"PTP task", 		TaskPtp,		&PTPTaskTCB,		NULL, &PTPTaskStack[0], 		PTP_TASK_SIZE/10,			PTP_TASK_SIZE,			0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	
	#ifndef MASTER_485
	//{SLAVE485_TASK_PRIO, 		"Slave485 task", 	TaskSlave485, 	&Slave485TaskTCB, 	NULL, &Slave485TaskStack[0],	SLAVE485_TASK_SIZE/10,		SLAVE485_TASK_SIZE,		0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#else
	{MASTER_485_RX_TASK_PRIO, 	"Master485 Rx task",TaskMaster485Rx,&Master485RxTaskTCB,NULL, &Master485RxStack[0],		MASTER_485_RX_TASK_SIZE/10,	MASTER_485_RX_TASK_SIZE,0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif

	{MASTER_TASK_PRIO, 			"Master task", 		TaskMaster,		&MasterTaskTCB,		NULL, &MasterTaskStack[0], 		MASTER_TASK_SIZE/10,		MASTER_TASK_SIZE,		0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	{SERVER_TASK_PRIO,			"Server task",		TaskServer, 	&ServerTaskTCB, 	NULL, &ServerTaskStack[0],		SERVER_TASK_SIZE/10,		SERVER_TASK_SIZE,		0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	{USB_TASK_PRIO,				"USB task",			TaskUsb, 		&USBTaskTCB, 		NULL, &USBTaskStack[0],			USB_TASK_SIZE/10,			USB_TASK_SIZE,			0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	{CAN_TASK_PRIO, 			"CAN task", 		TaskCAN,		&CANTaskTCB,		NULL, &CANTaskStack[0], 		CAN_TASK_SIZE/10,			CAN_TASK_SIZE,			0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	
	#if ETHERNET_TCP_SERVER > 0
	{WEB_TASK_PRIO, 			"Web task", 		TaskWeb, 		&WEBTaskTCB, 		NULL, &ServerTaskStack[0], 		WEB_TASK_SIZE/10, 			WEB_TASK_SIZE, 			0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif

	#ifdef MASTER_485
	{MASTER_485_TX_TASK_PRIO, 	"Master485 Tx task",TaskMaster485Tx,&Master485TxTaskTCB,NULL, &Master485TxStack[0],		MASTER_485_TX_TASK_SIZE/10,	MASTER_485_TX_TASK_SIZE,0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif
	
	#ifdef TASK_LED_STATUS_DISPLAY
	{LED_STATUS_DISPLAY_TASK_PRIO,	"Led task",		TaskLedStatusDisplay,	&LedStatusDisplayTaskTCB,		NULL, &LedStatusDisplayTaskStack[0],		LED_STATUS_DISPLAY_TASK_SIZE/10,		LED_STATUS_DISPLAY_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif
	
	#ifdef DEBUGTASK
	{DEBUG_TASK_PRIO,			"debug task",		TaskDebug,		&DEBUGTaskTCB,		NULL, &DEBUGTaskStack[0],		DEBUG_TASK_SIZE/10, 	DEBUG_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif
	
	{PIDProc_TASK_PRIO, 		"PIDProc task", 	TaskPIDProc,	&PIDProcTaskTCB,	NULL, &PIDProcTaskStack[0], 	PIDProc_TASK_SIZE/10,	PIDProc_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
*/
	#ifdef TEST_DMA_POLLING_MODE
	//{DMA_UART1_TX_TASK_PRIO,	"Dma Uart1 Tx task",TaskDmaUart1Tx,	&DmaUart1TxTaskTCB,	NULL, &DmaUart1TxTaskStack[0],	DMA_UART1_TX_TASK_SIZE/10, DMA_UART1_TX_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	{DMA_UART1_RX_TASK_PRIO,	"Dma Uart1 Rx task",TaskDmaUart1Rx, &DmaUart1RxTaskTCB, NULL, &DmaUart1RxTaskStack[0],	DMA_UART1_RX_TASK_SIZE/10, DMA_UART1_RX_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif

	#ifdef TEST_DMA_IDLE_MODE
	{DMA_UART1_TASK_PRIO,		"Dma Uart1 task",	TaskDmaUart1,	&DmaUart1TaskTCB,	NULL, &DmaUart1TaskStack[0],	DMA_UART1_TASK_SIZE/10, DMA_UART1_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	//{DMA_UART5_TAK_PRIO,		"Dma Uart5 task",	TaskDmaUart5,	&DmaUart5TaskTCB,	NULL, &DmaUart5TaskStack[0],	DMA_UART5_TASK_SIZE/10, DMA_UART5_TASK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif
	
	/* !!!!!!! 在这行的前面添加任务     !!!!!!! */

	/*
	{PLC_FSM_TASK_PRIO, 	"PLC FSM task", 			PlcFsmTask, 		&PlcFsmTaskTCB, 		NULL, &PLC_FSM_TASK_STK[0], 	PLC_FSM_STK_SIZE/10,	PLC_FSM_STK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},

	#ifndef SLAVE
	{PLC_TX_TASK_PRIO,	 "PLC Tx task", 				PlcTxHandleTask,	&PLCTxDataTaskTCB,		NULL, &PLC_TX_TASK_STK[0],		PLC_TX_STK_SIZE/10, 	PLC_TX_STK_SIZE,	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},	
	#else
	{PLC_RX_TASK_PRIO,	 "PLC Rx task",				PlcRxHandleTask,	&PLCRxDataTaskTCB, 	NULL, &PLC_RX_TASK_STK[0], 		PLC_RX_STK_SIZE/10, 	PLC_RX_STK_SIZE, 	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif
	*/

	#ifdef TASK_CHECK
	{CHECK_USEAGE_TASK_PRIO,	"Check Usage task", TaskCheckUsage, &CheckUsageTaskTCB, NULL, &CHECK_USAGE_TASK_STK[0], CHECK_USEAGE_STK_SIZE/10,  	CHECK_USEAGE_STK_SIZE, 	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
	#endif
#else
	{SHELL_TASK_PRIO, 			"Shell task", 		TaskShell, 		&ShellTaskTCB, 		NULL, &SHELL_TASK_STK[0], 		SHELL_STK_SIZE/10, 		SHELL_STK_SIZE, 	0, 0, NULL, OS_OPT_TASK_STK_CHK|OS_OPT_TASK_STK_CLR, NULL},
#endif	
};
const TASK_TABLE_CFG_ST stTaskTableCfg = {stTaskTable, ITEM_OF(stTaskTable)};
const TASK_TABLE_CFG_ST *pstTaskTableCfg = &stTaskTableCfg;

/***************************************************************** 定时器相关 **************************************************************************/
#if 0
OS_TMR 	stNULLTimer;
#else
OS_TMR 	stRtcAddSecTimer;			/* RtcAddSecond定时器 */
OS_TMR 	stUartDmaTimer;				/* UartDma定时器 */

#endif

const TIMER_INFO_CFG_ST stTimerTable[] = 
{
	#if 0
	{&stNULLTimer,				"NULL Timer",			0,	FIVE_MS_PERIOD, OS_OPT_TMR_PERIODIC,  NULL, 		NULL, NULL},
	#else
	
	{&stRtcAddSecTimer, 	 	"RtcAddSecond Timer", 	0, 	FIVE_MS_PERIOD * 200, 	OS_OPT_TMR_PERIODIC,  	RtcAddSecond, 		NULL, NULL},	// RTC 1s定时器
	#endif	
};
const TIMER_TABLE_CFG_ST stTimerTableCfg = {stTimerTable, ITEM_OF(stTimerTable)};
const TIMER_TABLE_CFG_ST *pstTimerTableCfg = &stTimerTableCfg;
/***************************************************************** 定时器相关 **************************************************************************/

/*******************************************************************************
* Function Name  : PrintTaskTableSize
* Description    : 打印当前所有任务表所占的结构体数组大小
* Input          : 
* Output         : 
* Return         : 
* Author         : 
*******************************************************************************/
void PrintTaskTableSize(void)
{
	printf("TaskTable size: %d\r\n", sizeof(stTaskTable));
}

#ifdef __cplusplus
}
#endif /* extern "C" */


