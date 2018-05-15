#ifndef __PRIVATE_H__
#define __PRIVATE_H__

#ifdef __cplusplus
extern "C" {
#endif

#include "stdio.h"
#include "os_cfg_app.h"

#define OS_TICKS_PER_SEC OS_CFG_TICK_RATE_HZ

#define RX8025     	1


//GPIO鏃堕挓浣胯兘缂栧彿瀹氫箟
#define GPIO_A_CLK			(1 << 0)
#define GPIO_B_CLK			(1 << 1)
#define GPIO_C_CLK			(1 << 2)
#define GPIO_D_CLK			(1 << 3)
#define GPIO_E_CLK			(1 << 4)
#define GPIO_F_CLK			(1 << 5)
#define GPIO_G_CLK			(1 << 6)
#define GPIO_H_CLK			(1 << 7)
#define GPIO_I_CLK			(1 << 8)


// 瀵瑰簲RCC_REG缁撴瀯浣撲腑鐨勬?荤嚎鍋忕Щ鍦板潃
#define RCC_AHB1				0x30	
#define RCC_AHB2				0x34
#define RCC_AHB3				0x38	
#define RCC_APB1				0x40	
#define RCC_APB2				0x44

// 瀵瑰簲RCC_REG缁撴瀯浣撲腑鐨勬?荤嚎澶嶄綅鍋忕Щ鍦板潃
#define RCC_AHB1RSTR			0x10	
#define RCC_AHB2RSTR			0x14
#define RCC_AHB3RSTR			0x18	
#define RCC_APB1RSTR			0x20	
#define RCC_APB2RSTR			0x24

#define BIT_SET(bit)			(1 << (bit))
#define BIT_MAX					31

// UART/USART 瀵瑰簲鐨勬?荤嚎澶栬鏃堕挓瀵勫瓨鍣ㄧ殑bit浣?
#define APB2Periph_USART1		(BIT_SET(4))
#define APB1Periph_USART2		(BIT_SET(17))
#define APB1Periph_USART3		(BIT_SET(18))
#define APB1Periph_UART4		(BIT_SET(19))
#define APB1Periph_UART5		(BIT_SET(20))
#define APB2Periph_USART6		(BIT_SET(5))

// UART鏃堕挓浣胯兘缂栧彿瀹氫箟
#define UART1_CLK			(1 << 4)

// SPI1鏃堕挓浣胯兘缂栧彿瀹氫箟
#define SPI1_CLK			(1 << 12)

// 任务切换时间
#if 0
#define TASK_SWITCH_TIME 	(OS_CFG_TICK_RATE_HZ / 10)
#else
#define TASK_SWITCH_TIME 	(OS_CFG_TICK_RATE_HZ)
#endif

#define 	YES				(1)
#define 	NO				(0)

typedef enum
{
	RECV_READY_STATUS = 0,		/* 准备接收状态 */
	RECVING_STATUS,				/* 正在接收状态 */
	RECV_END_STATUS				/* 接收完成状态 */
} RX_EVENT_STATUS;	/* 接收事件状态 */

#define     DRV_OK         ( 0)
#define     DRV_ERR1       (-1)
#define     DRV_ERR2       (-2)
#define     DRV_ERR3       (-3)
#define     DRV_ERR4       (-4)
#define     DRV_ERR5       (-5)
#define     DRV_ERR6       (-6)
#define     DRV_ERR7       (-7)
#define     DRV_ERR8       (-8)
#define     DRV_ERR(n)     (0 - (n))

#define     DRV_ERR_FUNC_UNSUPPORT  (-0x1000)  //閿欒鐮侊紝琛ㄧず鍔熻兘涓嶆敮鎸?
#define     DRV_ERR_NO_MEMORY       (-0x1001)  //閿欒鐮侊紝琛ㄧず鍐呭瓨绌洪棿涓嶈冻

#ifndef NULL
#define NULL ((void *)0)
#endif

// 鏁扮粍鐨勫厓绱犱釜鏁?
#define ITEM_OF(array)	(sizeof(array) / sizeof(array[0]))

#define _ALIGN_(x,a)    (((x)+(a)-1) & ~(a-1))     


#define INIT_EVENTS_FLAGS_VALUE		0x00	// 事件标志组初始值

//#define DEBUG_FLAG	// 调试时用的打印控制宏开关

#ifdef DEBUG_FLAG
#define DEBUG_TRACE		(printf("<%s>-line:%d\r\n", __FUNCTION__, __LINE__))
#else
#define DEBUG_TRACE
#endif

#define ERR_TRACE		(printf("ERROR: <%s>-line=%d\r\n", __FUNCTION__, __LINE__))


/********************************************* 可设置打印等级的打印函数的相关宏 ************************************************/
typedef enum 
{
	tlAlways = 0,
	tlError,
	tlWarning,
	tlInfo,
	tlVerbose
}TraceLevel;

// Construct debug message with file name and line number
#define __STR2__(x) #x
#define __STR1__(x) __STR2__(x)
#define __LOC__ __FILE__ "("__STR1__(__LINE__)") : message: "
	
///////////////////////////////////////////////////////////////////////////////
#define ENDOF(p)				((p)+1)			//	pointer to end of *p
#define INBETWEEN(l,x,u)	( ((x)>=(l)) && ((x)<=(u)) ) 
	
///////////////////////////////////////////////////////////////////////////////
// Macros to support debug message with function name 
#define FNAMEA                  __FUNCTION__ "() "
#define FENTERA                 FNAMEA ">>> "
#define FLEAVEA                 FNAMEA "<<< "
	
#define FTEXT(aCompileTimeString) _T(__FUNCTION__) _T("() ") _T(aCompileTimeString) _T("\n")
/********************************************* 可设置打印等级的打印函数的相关宏 ************************************************/	

#ifdef __cplusplus
}
#endif /* extern "C" */
#endif /*end of  __DRIVERCONFIG_H__*/

