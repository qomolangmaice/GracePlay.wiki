#define DRIVERCFG_C
#ifdef __cplusplus
extern "C" {
#endif

#include "stdio.h"

#include "DevId.h"
#include "Private.h"
#include "DriverConfig.h"
#include "GpioDriver.h"
#include "UartDriver.h"
#include "DMaUartDriver.h"
#include "Usrtimer.h"

s32 DRV_GetBoardName()
{
	return HopeSunU1;	//单板类型
}

/*================================================================================*
* DI Drvier Config
*================================================================================*/
static const DI_PORT_CFG stDiPortCfg[] = {
 	 // 端口号     	模式
/*01*/ {PORTC(3), GPIO_Mode_IN},
/*02*/ {PORTC(4), GPIO_Mode_IN}, 
};
static const DI_CFG stDiCfg = {stDiPortCfg, sizeof(stDiPortCfg)/sizeof(stDiPortCfg[0])};
const DI_CFG *pstDiCfg = &stDiCfg;

/*================================================================================*
* DO Drvier Config
*================================================================================*/
static const DO_PORT_CFG stDoPortCfg[] = {
    //  端口号 		模式 				关联do 	极性 默认电平
/*01*/ {PORTE(0),	GPIO_Mode_OUT,	 0,		0,	GPIO_HIGH},
/*02*/ {PORTF(12),	GPIO_Mode_OUT,	31,		0,	GPIO_LOW},
};
static const DO_CFG stDoCfg = {stDoPortCfg, 31};//表格31后面为关联do，对外不可用
const DO_CFG *pstDoCfg = &stDoCfg;

/*================================================================================*
* LED Drvier Config
*================================================================================*/
const LED_PORT_CFG u16LedCfg[] =
{  /* 管脚号	  管脚极性 */
	{PORTG(5), 	1},
	{PORTG(6), 	1},
	{PORTG(0), 	0},
	{PORTG(1), 	0},
	{PORTG(2), 	0},
	{PORTG(3), 	0},
	{PORTG(4), 	0},
};
const LED_CFG stLedCfg = {u16LedCfg, ITEM_OF(u16LedCfg)};
const LED_CFG *pstLedCfg = &stLedCfg;

/*================================================================================*
* PLC Drvier Config
*================================================================================*/			
UART_CFG stPlcUartCfg = 
/* 串口波特率，	字长，	停止位，				校验位	*/
{ 57600, 	8, 		UART_StopBits_1, 	PARITY_NONE};
const PLC_DRV_CFG_ST stPlcDrvCfg = 
/* T_REQ管脚  	复位管脚 		时钟管脚 	   PLC发送Pin 	  PLC接收Pin 	PLC UART复用模式	 PLC串口ID 	PLC串口相关配置    */
{ PORTB(7), PORTE(15), 	PORTA(8), PORTB(11), PORTB(10), GPIO_AF_USART3, USART3, 	&stPlcUartCfg};
const PLC_DRV_CFG_ST *g_pstPlcDrvCfg = &stPlcDrvCfg;

/*================================================================================*
* 	UART的多路复用配置表 
*================================================================================*/
const UART_MUX_ST stUartMux[UART_PORT_NUM] = 
{
/*   	  MUX_A的复用管脚	 	MUX_B的复用管脚	MUX_C 的复用管脚				复用功能状态	*/
/* UART1 */	{PORTF(5), 		PORTF(6), 		PORTF(7), 			MUX_PIN_LOW	},
/* UART2 */ {PORT_NULL,		PORT_NULL,		PORT_NULL,			MUX_PIN_OFF	},
/* UART3 */	{PORTF(2), 		PORTF(3), 		PORTF(4), 			MUX_PIN_HIGH},
/* UART4 */	{PORT_NULL,		PORT_NULL,		PORT_NULL,			MUX_PIN_OFF	},
/* UART5 */	{PORT_NULL,		PORT_NULL,		PORT_NULL,			MUX_PIN_OFF	},
/* UART6 */	{PORTF(8), 		PORTF(9), 		PORTF(10), 			MUX_PIN_LOW},
};
const UART_MUX_CFG_ST stUartMuxCfg = {stUartMux, ITEM_OF(stUartMux)};
const UART_MUX_CFG_ST *pstUartMuxCfg = &stUartMuxCfg;

#if 0
// 串口DMA接收缓冲区
u8 g_u8Uart2DmaRxBuf[UART_DMA_BUF_SIZE] = {0};
u8 g_u8Uart6DmaRxBuf[UART_DMA_BUF_SIZE] = {0};

// 串口DMA发送缓冲区
u8 g_u8Uart2DmaTxBuf[UART_DMA_BUF_SIZE] = {0};
u8 g_u8Uart6DmaTxBuf[UART_DMA_BUF_SIZE] = {0};

/*================================================================================*
* UART Drvier Config
*================================================================================*/
const UART_PIN_CFG stUartPinCfg[UART_PORT_NUM] = 
{		/*	   端口组				PIN复用模式 	  UART多路复用			使能管脚		   极性	 硬件控制		 	串口通信模式 			DMA接收缓冲区地址			DMA接收长度 			DMA发送缓冲区地址				DMA发送长度*/
/* UART1 */ {UART_PORT_GROUP_0, 	0,			MUX_ON, 		PORT_NULL,		0,		0,			INT_MODE,		NULL,				0,					NULL,					0},
/* UART2 */ {UART_PORT_GROUP_1, 	0,			MUX_OFF,		PORT_NULL,		0,		0,			CIRCULAR_MODE,	g_u8Uart2DmaRxBuf,	UART_DMA_BUF_SIZE,	g_u8Uart2DmaTxBuf,		UART_DMA_BUF_SIZE},
/* UART3 */ {UART_PORT_GROUP_1, 	0,			MUX_ON, 		PORTB(7),		0,		0,			0,				NULL,				0,					NULL,					0},
/* UART4 */ {UART_PORT_NO_USE,		0,			MUX_OFF,		PORT_NULL,		0,		0,			0,				NULL,				0,					NULL,					0},
/* UART5 */ {UART_PORT_NO_USE,		0,			MUX_OFF,		PORT_NULL,		0,		0,			0,				NULL,				0,					NULL,					0},
/* UART6 */ {UART_PORT_GROUP_0,		0,			MUX_ON, 		PORT_NULL,		0,		0,			IDLE_DMA_MODE,	g_u8Uart6DmaRxBuf,	UART_DMA_BUF_SIZE,	g_u8Uart6DmaTxBuf,		UART_DMA_BUF_SIZE},
};	   
#else
// 串口DMA接收缓冲区
u8 g_u8Uart2DmaRxBuf[UART_DMA_BUF_SIZE] = {0};
u8 g_u8Uart6DmaRxBuf[UART_DMA_BUF_SIZE] = {0};

// 串口DMA发送缓冲区
u8 g_u8Uart2DmaTxBuf[UART_DMA_BUF_SIZE] = {0};
u8 g_u8Uart6DmaTxBuf[UART_DMA_BUF_SIZE] = {0};

/*================================================================================*
* UART Drvier Config
*================================================================================*/
const UART_PIN_CFG stUartPinCfg[UART_PORT_NUM] = 
{		/*	   端口组				PIN复用模式 	  UART多路复用			使能管脚		   极性	 硬件控制		 	串口通信模式 			DMA接收缓冲区地址			DMA接收长度 			DMA发送缓冲区地址				DMA发送长度*/
/* UART1 */ {UART_PORT_GROUP_0, 	0,			MUX_ON, 		PORT_NULL,		0,		0,			INT_MODE,		NULL,				0,					NULL,					0},
/* UART2 */ {UART_PORT_GROUP_1, 	0,			MUX_OFF,		PORT_NULL,		0,		0,			CIRCULAR_MODE,	g_u8Uart2DmaRxBuf,	UART_DMA_BUF_SIZE,	g_u8Uart2DmaTxBuf,		UART_DMA_BUF_SIZE},
/* UART3 */ {UART_PORT_GROUP_1, 	0,			MUX_ON, 		PORTB(7),		0,		0,			0,				NULL,				0,					NULL,					0},
/* UART4 */ {UART_PORT_NO_USE,		0,			MUX_OFF,		PORT_NULL,		0,		0,			0,				NULL,				0,					NULL,					0},
/* UART5 */ {UART_PORT_NO_USE,		0,			MUX_OFF,		PORT_NULL,		0,		0,			0,				NULL,				0,					NULL,					0},
/* UART6 */ {UART_PORT_GROUP_0,		0,			MUX_ON, 		PORT_NULL,		0,		0,			IDLE_DMA_MODE,	g_u8Uart6DmaRxBuf,	UART_DMA_BUF_SIZE,	g_u8Uart6DmaTxBuf,		UART_DMA_BUF_SIZE},
};	
#endif

/* PORT_NULL 表示没有收发使用脚 */
const UART_DEV_CFG stUartDevCfg = {stUartPinCfg, UART0_ID, 921600};
const UART_DEV_CFG *pstUartDevCfg = &stUartDevCfg;

/*================================================================================*
* 通用定时器 Drvier Config
*================================================================================*/
const GPTIMER_ST stGpTimer[] = 
{
	{GPTIMER0_ID, 10, 8400, DRV_UartCutTimer, NULL},	// 1ms定时器
};
const GPTIMER_CFG_ST stGpTimerCfg = {stGpTimer, ITEM_OF(stGpTimer)};
const GPTIMER_CFG_ST *pstGpTimerCfg = &stGpTimerCfg;


/*================================================================================*
* AI Drvier Config
*================================================================================*/
static const AI_PORT_CFG stAiPortCfg[] = {
 	 //端口号     	模式
/*01*/ {PORTA(0)},
/*02*/ {PORTA(3)}, 
/*03*/ {PORTA(4)},
/*04*/ {PORTA(5)}, 
};
static const AI_CFG stAiCfg = {stAiPortCfg, sizeof(stAiPortCfg)/sizeof(stAiPortCfg[0])};
const AI_CFG *pstAiCfg = &stAiCfg;

/*================================================================================*
* 按键 Drvier Config
*================================================================================*/
static const KEY_PORT_CFG stKeyPortCfg[] = {
 	 //端口号		按下的电平
/*01*/ {PORTE(14) , 0},
};
static const KEY_CFG stKeyCfg = {stKeyPortCfg, sizeof(stKeyPortCfg)/sizeof(stKeyPortCfg[0])};
const KEY_CFG *pstKeyCfg = &stKeyCfg;

#ifdef __cplusplus
}
#endif /* extern "C" */


