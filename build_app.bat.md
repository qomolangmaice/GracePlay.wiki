@echo off

echo=
echo [#] build_app start ...

:: 工程目录
set PRJ_DIR=..\..

set MDK_DIR=C:\Keil_v5
set TOOL_DIR=%MDK_DIR%\ARM\ARMCC\bin
set INCLUDE_DIR=-I %MDK_DIR%\PACK\Keil\STM32F4xx_DFP\2.11.0^
				-I %MDK_DIR%\CMSIS\Include^
				-I %MDK_DIR%\ARMCC\include^
				-I %PRJ_DIR%\cmsis\inc^
				-I %PRJ_DIR%\bsp\m4_drv\inc^
				-I %PRJ_DIR%\bsp\brd_drv\inc^
				-I %PRJ_DIR%\bsp\brd_drv\config^
				-I %PRJ_DIR%\common\inc^
				-I %PRJ_DIR%\platform_app\main\board\inc^
				-I %PRJ_DIR%\platform_app\task\inc^
				-I %PRJ_DIR%\platform_app\timer\inc^
				-I %PRJ_DIR%\platform_app\framework\inc^
				-I %PRJ_DIR%\platform_app\app_config\inc^
				-I %PRJ_DIR%\components\Modbus\Modbus\inc^
				-I %PRJ_DIR%\components\Ptp\Ptp\inc^
				-I %PRJ_DIR%\components\FATFS\FATFS\src^
				-I %PRJ_DIR%\components\FATFS\FATFS\exfuns^
				-I %PRJ_DIR%\components\LWIP\LWIP^
				-I %PRJ_DIR%\components\LWIP\LWIP\arch^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include\lwip^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include\ipv4^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include\ipv4\lwip^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include\netif^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include\posix^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip-1.4.1\src\include\posix\sys^
				-I %PRJ_DIR%\components\LWIP\LWIP\lwip_app\lwip_comm^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\uC-CPU^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\uC-CPU\ARM-Cortex-M4\RealView^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\uC-LIB^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\UCOS_BSP^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\uCOS_CONFIG^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\uCOS-III\Source^
				-I %PRJ_DIR%\components\UCOSIII\UCOSIII\uCOS-III\Ports\ARM-Cortex-M4\Generic\RealView^
				-I %PRJ_DIR%\components\USB\USB\STM32_USB_HOST_Library\Core\inc^
				-I %PRJ_DIR%\components\USB\USB\STM32_USB_HOST_Library\Class\MSC\inc^
				-I %PRJ_DIR%\components\USB\USB\STM32_USB_OTG_Driver\inc^
				-I %PRJ_DIR%\components\USB\USB\USB_APP^
				-I %PRJ_DIR%\components\WebServer\WebServer^
				-I %PRJ_DIR%\platform_app\modules\ntc\inc^
				-I %PRJ_DIR%\platform_app\modules\PtpApp\inc

::汇编文件编译选项
::--cpu Cortex-M4.fp cpu型号是Cortex-M4.fp
::--pd "__UVISION_VERSION SETA 514"  编译之前将__UVISION_VERSION赋值为514，后者同理
set ASM_BUILD_OPTION=--cpu Cortex-M4.fp -g --apcs=interwork --pd "__UVISION_VERSION SETA 514" --pd "STM32F407xx SETA 1"

::C文件编译选项
:: 注意: 编译选项要和Keil工程中的编译选项保持一致
set C_BUILD_OPTION=-c --cpu Cortex-M4.fp -g -O0 --apcs=interwork --split_sections -D__UVISION_VERSION="514" -DUSE_STDPERIPH_DRIVER -DSTM32F40_41xxx -D__FPU_USED="1" -DUSE_USB_OTG_FS

::单板名字
set BOARD_NAME=HopeSunU1
::保存编译出来的.o文件 
set MAIN_OBJ=

::引用的库路径 
set LIB_NAME="%PRJ_DIR%\bsp\m4_drv\lib\CortexM4Driver.lib"^
			 "%PRJ_DIR%\bsp\brd_drv\lib\M4BoardDriver.lib"^
			 "%PRJ_DIR%\components\FATFS\lib\FATFS.lib"^
			 "%PRJ_DIR%\components\LWIP\lib\lwip-1.4.1.lib"^
			 "%PRJ_DIR%\components\UCOSIII\lib\UCOSIII.lib"^
			 "%PRJ_DIR%\components\USB\lib\USB.lib"^
			 "%PRJ_DIR%\components\Ptp\lib\Ptp.lib"^
			 "%PRJ_DIR%\components\Modbus\lib\Modbus.lib"^
			 "%PRJ_DIR%\components\WebServer\lib\WebServer.lib"

::编译startup_stm32f40xx.s文件
::%TOOL_DIR%\armasm %ASM_BUILD_OPTION% %INCLUDE_DIR% --list "startup_stm32f40xx.lst" --xref -o "startup_stm32f40xx.o" --depend "%startup_stm32f40xx.d" ..\cmsis\src\startup_stm32f40xx.s

::=========================================================================================================
:: 编译cmsis\src\目录下的s文件
set CMSIS_DIR=%PRJ_DIR%\cmsis\src
set STARTUP_FILE_NAME=startup_stm32f40_41xxx
call :BuildAsmSourceCode %STARTUP_FILE_NAME% %CMSIS_DIR%
::=========================================================================================================
:: 编译cmsis\src\目录下的C文件
set M4_SYSTEM_FILE_NAME=system_stm32f4xx
call :BuildCSourceCode %M4_SYSTEM_FILE_NAME% %CMSIS_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译common\src\目录下的C文件
set COMMON_DIR=%PRJ_DIR%\common\src
set COMMON_FILE_NAME=console delay Public queue sys syslib usart Usrtimer
for %%i in (%COMMON_FILE_NAME%) do call :BuildCSourceCode %%i %COMMON_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译platform_app\framework\src\目录下的C文件
set FRAMEWORK_DIR=%PRJ_DIR%\platform_app\framework\src
set FRAMEWORK_FILE_NAME=TaskFramework
call :BuildCSourceCode %FRAMEWORK_FILE_NAME% %FRAMEWORK_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译platform_app\app_config\src\目录下的C文件
set APP_CONFIG_DIR=%PRJ_DIR%\platform_app\app_config\src
set APP_CONFIG_FILE_NAME=ModbusConfig LedStatusDisplayCfg
for %%i in (%APP_CONFIG_FILE_NAME%) do call :BuildCSourceCode %%i %APP_CONFIG_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译platform_app\modules\PtpApp\src目录下的C文件
set PTP_APP_DIR=%PRJ_DIR%\platform_app\modules\PtpApp\src
set PTP_APP_FILE_NAME=MntrDataTable PtpDebugApp VersionCfg
for %%i in (%PTP_APP_FILE_NAME%) do call :BuildCSourceCode %%i %PTP_APP_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译platform_app\modules\ntc\src目录下的C文件
set NTC_DIR=%PRJ_DIR%\platform_app\modules\ntc\src
set NTC_FILE_NAME=ntc
for %%i in (%NTC_FILE_NAME%) do call :BuildCSourceCode %%i %NTC_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译platform_app\task\src目录下的C文件
set TASK_DIR=%PRJ_DIR%\platform_app\task\src
set TASK_FILE_NAME=TaskCAN^
				TaskCheckUsage^
				TaskDebug^
				TaskEthernet^
				TaskInitUser^
				TaskLedStatusDisplay^
				TaskMaster^
				TaskMaster485^
				TaskPIDProc^
				TaskPLC^
				TaskPtp^
				TaskSCI^
				TaskShell^
				TaskSlave485^
				TaskTimeProc^
				TaskUart^
				TaskUsb
for %%i in (%TASK_FILE_NAME%) do call :BuildCSourceCode %%i %TASK_DIR%
::=========================================================================================================

::=========================================================================================================
:: 编译platform_app\main\目录下的C文件
set MAIN_DIR=%PRJ_DIR%\platform_app\main
set MAIN_FILE_NAME=main
call :BuildCSourceCode %MAIN_FILE_NAME% %MAIN_DIR%
::=========================================================================================================

del %PRJ_DIR%\platform_app\main\*.bin

::生成烧写文件
for %%i in (%BOARD_NAME%) do call :LinkObj %%i %~1

echo [#] build_app finish

del .\*.o
del .\*.d
del .\*.crf
del .\*.lst

::延迟时间
for /l %%i in (1,1,10000) do echo %%i>nul

::cd ../
if %ERRORLEVEL% == 0 (echo [#] Compile Ok!) ELSE goto Compile_exception
goto :eof

REM 子程序，用于判断脚本编译是否出错
:compile_exception
echo [#] Compile error!
exit 1
goto :eof

:: 编译C源码的批处理函数
:BuildCSourceCode
echo=
echo [#] Compiling %2\%1.c
%TOOL_DIR%\armcc %C_BUILD_OPTION% %INCLUDE_DIR% -o "%1.o" --omf_browse "%1.crf" --depend "%1.d" %2\%1.c
set MAIN_OBJ=%MAIN_OBJ%"%1.o" 
goto :eof

:BuildAsmSourceCode
echo=
echo [#] Compiling %2\%1.s
%TOOL_DIR%\armasm %ASM_BUILD_OPTION% %INCLUDE_DIR% -o "%1.o" --list "%1.lst" --xref --depend "%1.d" %2\%1.s
set MAIN_OBJ=%MAIN_OBJ%"%1.o" 
goto :eof

:LinkObj
echo [#] build %1

::驱动配置文件
::%TOOL_DIR%\armcc %C_BUILD_OPTION% %INCLUDE_DIR% -o "DriverConfig.o" --omf_browse "DriverConfig.crf" --depend "DriverConfig.d" %PRJ_DIR%\bsp\brd_drv\config\%1\DriverConfig.c

::任务配置文件
::%TOOL_DIR%\armcc %C_BUILD_OPTION% %INCLUDE_DIR% -o "TaskConfig.o" --omf_browse "TaskConfig.crf" --depend "TaskConfig.d" %PRJ_DIR%\platform_app\main\board\src\%1\%1.c


::驱动配置文件
::=========================================================================================================
:: 编译bsp\brd_drv\config\目录下的C文件
set DRV_CONFIG_DIR=%PRJ_DIR%\bsp\brd_drv\config\%1
set DRV_CONFIG_FILE_NAME=DriverConfig
call :BuildCSourceCode %DRV_CONFIG_FILE_NAME% %DRV_CONFIG_DIR%
::=========================================================================================================

::任务配置文件
::=========================================================================================================
:: 编译platform_app\main\board\src\目录下的C文件
set BOARD_DIR=%PRJ_DIR%\platform_app\main\board\src\%1
set BOARD_FILE_NAME=%1
call :BuildCSourceCode %BOARD_FILE_NAME% %BOARD_DIR%
::=========================================================================================================


set EXECUTE_DIR=%PRJ_DIR%\platform_app\main
set ARMLIBDIR=--libpath %MDK_DIR%\ARM\ARMCC\lib
set SCAT_DIR=--strict --scatter %PRJ_DIR%\platform_app\main\board\src\%1\%1.sct

::%2 %TOOL_DIR%\armlink.exe %MAIN_OBJ% DriverConfig.o TaskConfig.o %LIB_NAME% --cpu Cortex-M4.fp %SCAT_DIR% --summary_stderr --info summarysizes  --map --xref --callgraph --symbols --info sizes --info totals --info=unused,stack,summarystack --info veneers --list %EXECUTE_DIR%\%1.map -o %EXECUTE_DIR%\%1.axf %ARMLIBDIR%
%2 %TOOL_DIR%\armlink.exe %MAIN_OBJ% %LIB_NAME% --cpu Cortex-M4.fp %SCAT_DIR% --summary_stderr --info summarysizes  --map --xref --callgraph --symbols --info sizes --info totals --info=unused,stack,summarystack --info veneers --list %EXECUTE_DIR%\%1.map -o %EXECUTE_DIR%\%1.axf %ARMLIBDIR%

%TOOL_DIR%\fromelf.exe --bin -o %EXECUTE_DIR%\%1.bin %EXECUTE_DIR%\%1.axf
%TOOL_DIR%\fromelf.exe --i32 --output %EXECUTE_DIR%\%1.hex %EXECUTE_DIR%\%1.axf
del %EXECUTE_DIR%\%1.axf
::del %EXECUTE_DIR%\%1.map
::del %EXECUTE_DIR%\%1.hex
del %EXECUTE_DIR%\%1.htm

goto :eof
