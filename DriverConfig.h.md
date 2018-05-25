#ifndef __DRIVERCONFIG_H__
#define __DRIVERCONFIG_H__

#include "typedef.h"

#include "stm32f4xx.h"


#include "UartDriver.h"

#ifdef __cplusplus
extern "C" {
#endif

#ifdef DRIVERCFG_C
#define DRIVERCFG_PUBLIC
#define DRIVERCFG_CONST
#else
#define DRIVERCFG_PUBLIC extern
#define DRIVERCFG_CONST  const
#endif

#define IO_LATCH	1

#define SUB_PORT_LEN 	9 /* 指0~8位长 */

#define HopeSunU1		0x01	/* 第一块单板 */


// UART的多路复用管脚状态
#define MUX_PIN_LOW		0
#define MUX_PIN_HIGH	1
#define MUX_PIN_OFF		2

// UART的多路复用开启状态
#define MUX_OFF			0
#define MUX_ON			1

// 串口的DMA缓冲区大小
#define 	UART_DMA_BUF_SIZE			1024

// 串口的DMA缓冲区保留大小，为了解决缓冲区接近满的情况下，
// 将DMA内存接收地址从尾部(UART_DMA_BUF_SIZE - UART_DMA_RESERVED_SIZE)改到头部(0), 避免下次接收丢帧
#define		UART_DMA_RESERVED_SIZE		50



/*================================================================================*
*DIDO 类型定义
*================================================================================*/
typedef enum 
{
    IO_GPIO = 0,
	IO_AD,
    IO_TYPE_NUM
}IO_TYPE;/* io类型，对应该引脚定义的9~10位 */


/*================================================================================*
* DI 类型定义
*================================================================================*/
typedef struct 
{
    u16	u16Port;
    u16	u16Para; //当port为普通GPIO，则为GPIO模式，若为AD则为阈值
}DI_PORT_CFG;
typedef struct 
{
    const DI_PORT_CFG	*pstDiPortCfg;
    u16	u16Num; // di gpio个数
}const DI_CFG;
DRIVERCFG_PUBLIC const DI_CFG *pstDiCfg;

/*================================================================================*
* DO 类型定义
*================================================================================*/
typedef struct
{
	u16 u16Port;
	u8	u8Mode;					// 输入输出模式
	u8	u8UnitDo		: 6;	// 关联do
	u8	u8Polar			: 1;	// 极性, 0表示输出不反相, 1表示输出反相
	u8	u8DefaultVale	: 1;	// 默认电平
}DO_PORT_CFG;	
typedef struct
{
	const DO_PORT_CFG *pstDoPortCfg;
	u16 u16Num;		// do个数
}DO_CFG;
DRIVERCFG_PUBLIC const DO_CFG *pstDoCfg;

/*
 * LED Driver Config
 */
typedef struct 
{
	u16 u16Port; 	// LED引脚
	u8	u8Polar;	// 引脚极性, 1: 硬件有取反, 0: 未取反
} LED_PORT_CFG;
typedef struct 
{
	const LED_PORT_CFG *pstLedPort;		// LED引脚数组首地址
	u8	u8Num;							// LED引脚个数
}LED_CFG;			// LED驱动配置
DRIVERCFG_PUBLIC const LED_CFG *pstLedCfg;


/* UART的多路复用数据结构 */
typedef struct
{
	u16 u16MuxAPin;		/* UART的MUX_A 的复用管脚 */
	u16 u16MuxBPin;		/* UART的MUX_B 的复用管脚 */
	u16 u16MuxCPin;		/* UART的MUX_C 的复用管脚 */
	u8 u8PinStatus : 1;	/* UART的复用功能状态，0: 所有复用管脚电平全给低；1: 所有复用管脚电平全给高; 2: 禁用*/
} UART_MUX_ST;
typedef struct
{
	const UART_MUX_ST *pstUartMux;
	u8 u8Num;
}UART_MUX_CFG_ST;
DRIVERCFG_PUBLIC const UART_MUX_CFG_ST *pstUartMuxCfg;


/*     参考UartDriver.c中DRV_UartGpioCfg函数
						    UART端口组0		     UART端口组1          UART端口组2
                             UART_PORT_GROUP_0        UART_PORT_GROUP_1    UART_PORT_GROUP_2
const UART_PIN stUartPin[UART_PORT_NUM][3] = {
			// UART1  	{{PORTA(9), PORTA(10)},{PORTB(6),PORTB(7)  },{0,0}},
			// UART2  	{{PORTA(2), PORTA(3) },{PORTD(5),PORTD(6)  },{PORTA(2),PORTD(6)}},
			// UART3  	{{PORTC(10),PORTC(11)},{PORTB(10),PORTB(11)},{PORTD(8),PORTD(9)}},
			// UART4  	{{PORTA(0), PORTA(1) },{PORTC(10),PORTC(11)},{0,0}},
			// UART5  	{{PORTC(12),PORTD(2)}, {0,                0},{0,0}},
			// UART6  	{{PORTC(6), PORTC(7) },{PORTG(14),PORTG(9)}, {0,0}}};
*/
typedef enum
{
	UART_PORT_GROUP_0 = 0,
	UART_PORT_GROUP_1 = 1,
	UART_PORT_GROUP_2 = 2,
	
	UART_PORT_NO_USE		
} UART_PORT_GROUP_ID_E;
/*
 * UART Driver Config
 */
typedef struct
{	
	u8 	u8Port;				/* 串口选组，0表示没有使用，1表示选第1组，2表示选第2组 */
	u8 	u8AfMode;			/* 串口复用功能 0表示推挽 1表示开漏 */
	u8 	u8UartMuxStatus;		/* 串口的多路复用功能状态，0:表示禁用多路复用；1:表示使用串口多路复用 */
	u16 u16EnablePin;		/* 收发切换使能引脚 - 485 */
	u8 	u8Polar;				/* 收发切换使能引脚极性(当使用防挂死芯片，管脚初始化电平应该为硬件默认电平)*/
	u8 	u8HardDe;			/* 1:硬件使用防挂死芯片，软件需要及时切换CLR信号;0:不使用防挂死芯片 */
	u8  u8UartCommMode;		/* 串口通信模式 */
	u8  *pu8DmaRxBuf;		/* Dma接收缓冲地址 */
	u16 u16DmaRxLen;		/* Dma接收缓冲大小 */
	u8 	*pu8DmaTxBuf;		/* Dma发送缓冲地址 */
	u16 u16DmaTxLen;		/* Dma发送缓冲大小 */
} UART_PIN_CFG;
typedef struct 
{
	const UART_PIN_CFG *pstUartPinCfg;	/* 串口引脚配置组首址 */
	u32 u32DebugPort;					/* 串口调试串口序号 */
	u32 u32DebugPortBaud;				/* 调试串口的波特率 */
} UART_DEV_CFG;
DRIVERCFG_PUBLIC const UART_DEV_CFG *pstUartDevCfg;

DRIVERCFG_PUBLIC u8 g_u8Uart1DmaTxBuf[UART_DMA_BUF_SIZE];
DRIVERCFG_PUBLIC u8 g_u8Uart2DmaTxBuf[UART_DMA_BUF_SIZE];
DRIVERCFG_PUBLIC u8 g_u8Uart6DmaTxBuf[UART_DMA_BUF_SIZE];

/*
 * PLC Driver Config
 */
typedef struct
{
	u16 u16PlcTreqGpio;		/* PLC的T_REQ管脚GPIO */ 
	u16 u16PlcResetGpio;	/* PLC的复位管脚GPIO */ 
	u16 u16PlcClkGpio;		/* PA8管脚，给ST7580供时钟 */ 
	u16 u16PlcTxGpio;		/* PLC Tx pin */ 
	u16 u16PlcRxGpio;		/* PLC Rx Pin */ 
	u16 u16PlcUartAfMode;	/* PLC UART 复用模式 */
	USART_TypeDef *pst16UartId;			/* PLC对应的串口ID */
	UART_CFG *pstUartCfg;	/* PLC的串口相关配置, 波特率，字长，校验位 */ 
} PLC_DRV_CFG_ST;
DRIVERCFG_PUBLIC const PLC_DRV_CFG_ST *g_pstPlcDrvCfg;

/*
 * GpTimer Driver Config
 */
typedef struct
{
	u16 u16GpTimerId;					// 通用定时器ID
	u16 u16TimerPeriod;					// 通用定时器自动重装值
	u16 u16TimerPrescaler;				// 时钟预分频数
	void (*pTimerFun)(void *para);		// 通用定时器回调函数
	void *pTimerPara;					// 通用定时器回调函数的参数
} GPTIMER_ST;
typedef struct
{
	const GPTIMER_ST *pstGpTimer;		// 通用定时器指针
	u8 u8TimerNum;						// 通用定时器个数
} GPTIMER_CFG_ST;
DRIVERCFG_PUBLIC const GPTIMER_CFG_ST *pstGpTimerCfg;

/*================================================================================*
* AI 类型定义
*================================================================================*/
typedef struct 
{
    u16	u16Port;
}AI_PORT_CFG;
typedef struct 
{
    const AI_PORT_CFG	*pstAiPortCfg;
    u16	u16Num; // Ai gpio个数
}const AI_CFG;
extern const AI_CFG *pstAiCfg;

/*================================================================================*
* 按键 类型定义
*================================================================================*/
typedef struct 
{
    u16	u16Port;
	u8	u8Polar;	// 按下电平
}KEY_PORT_CFG;
typedef struct 
{
    const KEY_PORT_CFG	*pstKeyPortCfg;
    u16	u16Num; // 按键 gpio个数
}const KEY_CFG;
extern const KEY_CFG *pstKeyCfg;

#ifdef __cplusplus
}
#endif /* extern "C" */
#endif /*end of  __DRIVERCONFIG_H__*/


