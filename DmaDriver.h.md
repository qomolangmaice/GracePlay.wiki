#ifndef __DMA_H
#define	__DMA_H	   

#include "sys.h"

void HwdqDMAPTMConfig(DMA_Stream_TypeDef *DMA_Streamx,u32 chx,u32 memDst,u32 parSrc,u16 ndtr);//配置DMAx_CHx
void HwdqDMAMTPConfig(DMA_Stream_TypeDef *DMA_Streamx,u32 chx,u32 parDest,u32 memSrc,u16 ndtr);//配置DMAx_CHx
void HwdqDMA_Enable(DMA_Stream_TypeDef *DMA_Streamx,u16 ndtr);	//使能一次DMA传输		   
#endif

