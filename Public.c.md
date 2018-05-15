#ifdef __cplusplus
extern "C" {
#endif

#include "Private.h"
#include "Public.h"

#include "UartDriver.h"

const u8 g_SoftVersion[10]__attribute__ ((at(0x8022000)))="HwDQev1.10";

void PrintSoftVersion(void)
{
	u32 i = 0;
	
	DRV_ExPrintf("software version: ");
	for (i = 0; i < ITEM_OF(g_SoftVersion); i++)
	{
		DRV_ExPrintf("%c", g_SoftVersion[i]);
	}
	DRV_ExPrintf("\r\n");
}

#ifdef __cplusplus
}
#endif /* extern "C" */


