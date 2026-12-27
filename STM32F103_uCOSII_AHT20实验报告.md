# 基于 STM32F103 的 uC/OS-II 移植与 AHT20 温湿度采集实验报告

| 项目 | 内容 |
|---|---|
| 学校/学院 | 重庆交通大学 信息科学与工程学院 |
| 班级 | 2024 级通信工程 01 班 |
| 姓名 | 杨林翰 |
| 学号 | 632407030222 |
| 主控芯片 | STM32F103C8T6，Cortex-M3，72 MHz |
| 操作系统 | uC/OS-II V2.93.01 |
| 固件库 | STM32 HAL 库 |
| 开发工具 | STM32CubeMX、Keil MDK-ARM、串口助手 |
| 传感器 | AHT20 数字温湿度传感器 |
| 日期 | 2026-12-23 |

> 说明：本报告对应源码已按默认接线生成。由于整理报告时未连接真实开发板、逻辑分析仪和示波器，报告不伪造实测波形与照片；文中给出的是协议分析、预期现象、关键代码和上板后需要补充的实测记录位置。

---

## 一、实验目的

1. 理解实时操作系统（RTOS）的任务调度、任务状态、优先级、任务栈和系统节拍等基本概念。
2. 完成 uC/OS-II 在 STM32F103C8T6 上的移植，构建至少 3 个周期任务。
3. 理解 I2C 总线的起始、停止、应答、时钟同步和数据有效性规则。
4. 区分软件 I2C 与硬件 I2C，掌握 GPIO 模拟 I2C 和 HAL 硬件 I2C 的实现方法。
5. 阅读 AHT20 数据手册，完成温湿度数据采集、换算、CRC 校验和串口输出。
6. 在多任务程序中将第 3 个串口任务改造为周期采集任务，理解 RTOS 下外设访问和任务延时。

---

## 二、实验环境与硬件连接

### 2.1 软件环境

- STM32CubeMX：生成 HAL 库、启动文件、时钟树和基础外设初始化代码。
- Keil MDK-ARM：编译、下载和调试，建议使用 ARM Compiler 5。
- uC/OS-II V2.93.01：使用 Silicon Labs 官方 `uC-OS2` 源码。
- 串口助手：Win10 下使用 XCOM、SSCOM、MobaXterm 等，参数为 `115200, 8N1`。
- 逻辑分析工具：示波器、逻辑分析仪，或 Keil 仿真环境中的逻辑分析窗口。

### 2.2 默认接线

| 模块引脚 | STM32 引脚 | 说明 |
|---|---|---|
| LED1 | PC13 | BluePill 板载 LED，通常低电平点亮 |
| LED2 | PB0 | 外接 LED，若为低电平点亮需修改 `LED2_ACTIVE_LOW` |
| USART1_TX / PA9 | USB-TTL RXD | 串口发送 |
| USART1_RX / PA10 | USB-TTL TXD | 串口接收 |
| AHT20 VDD | 3.3V | 建议就近放置 10 μF 去耦电容 |
| AHT20 GND | GND | 必须与 STM32、USB-TTL 共地 |
| AHT20 SCL | PB6 | 软件 I2C 或 I2C1_SCL |
| AHT20 SDA | PB7 | 软件 I2C 或 I2C1_SDA |

SCL 和 SDA 建议各接一只 `4.7 kΩ` 上拉电阻到 3.3V。若实际按照部分教程使用 PA1、PA2 驱动 LED，只需修改 `App/app_config.h` 中的 LED 端口和引脚宏。

---

## 三、任务一：uC/OS-II 移植与多任务程序

## 3.1 RTOS 与 uC/OS-II 的理解

裸机程序通常采用“主循环 + 延时函数”的结构。例如调用 `HAL_Delay(1000)` 时，CPU 会不断查询系统滴答计数，在延时结束前不能执行其他业务。即使按键扫描、传感器读取等功能写在同一个 `while (1)` 中，也只能按顺序轮询，某个函数阻塞会拖慢整个系统。

uC/OS-II 是抢占式实时内核。它把不同功能拆成独立任务，每个任务拥有自己的任务栈和 TCB（任务控制块）。当任务调用 `OSTimeDly()` 进入延时状态时，内核把 CPU 分配给其他就绪任务；延时到达后，任务重新进入就绪态。单核上的“并发”本质上是内核快速切换任务，但从宏观上看多个功能近似同时运行。

uC/OS-II 的主要特点包括：

- 基于优先级的抢占式调度，优先级数值越小，优先级越高；
- 每个任务有独立栈空间，栈大小需要根据局部变量、函数调用深度和 `printf` 等库函数消耗确定；
- 提供信号量、互斥量、邮箱、消息队列、事件标志等通信和同步机制；
- 通过 SysTick 产生周期性时钟节拍，驱动延时、超时和任务调度；
- 内核主体与 CPU 架构无关，移植时主要修改处理器相关的上下文切换和节拍代码。

## 3.2 CubeMX 基础工程配置

在 CubeMX 中选择 `STM32F103C8Tx`，主要配置如下：

| 配置项 | 设置 |
|---|---|
| RCC HSE | Crystal/Ceramic Resonator |
| 时钟树 | HSE 8 MHz，PLL ×9，HCLK 72 MHz |
| SYS Debug | Serial Wire，保留 SWD 下载接口 |
| SYS Timebase | SysTick |
| USART1 | Asynchronous，115200、8 数据位、无校验、1 停止位 |
| LED1 | PC13，GPIO_Output |
| LED2 | PB0，GPIO_Output |
| 工程工具链 | MDK-ARM V5 |
| 代码生成 | 每个外设生成独立 `.c/.h` 文件 |

若使用硬件 I2C，还需要在 CubeMX 中启用 I2C1：

- I2C 模式：I2C；
- 速率模式：Standard Mode；
- SCL：PB6；
- SDA：PB7；
- 时钟频率：100 kHz。

## 3.3 uC/OS-II 源码目录组织

从官方 `uC-OS2` 仓库取得源码后，在工程中建立如下目录：

```text
uCOS-II
├─ Source    # 内核无关源码
├─ Port      # Cortex-M3/ARMv7-M 移植文件
└─ Config    # os_cfg.h、app_cfg.h
```

本实验使用的移植文件为：

```text
Source/ucos_ii.c
Source/os_dbg_r.c
Ports/ARM-Cortex-M/ARMv7-M/os_cpu_c.c
Ports/ARM-Cortex-M/ARMv7-M/ARM/os_cpu.h
Ports/ARM-Cortex-M/ARMv7-M/ARM/os_cpu_a.asm
```

Keil 工程分组建议：

- `uCOS-Core`：只添加 `ucos_ii.c` 和 `os_dbg_r.c`；
- `uCOS-Port`：添加 `os_cpu_c.c` 和 `os_cpu_a.asm`；
- `App`：添加 `App` 目录中的业务代码。

`ucos_ii.c` 内部已经通过 `#include` 把 `os_core.c`、`os_task.c`、`os_time.c`、`os_sem.c` 等文件合并为一个编译单元。因此不能再把这些 `.c` 文件全部单独加入 Keil，否则会出现重复定义。`os_dbg_r.c` 不在该合并文件中，需要单独添加。

Include Paths 中加入：

```text
..\App
..\uCOS-II\Source
..\uCOS-II\Port
..\uCOS-II\Config
```

## 3.4 内核配置修改

`Config/os_cfg.h` 中修改以下宏：

```c
#define OS_APP_HOOKS_EN           0u
#define OS_MAX_TASKS             10u
#define OS_TICKS_PER_SEC       1000u
#define OS_TASK_STAT_EN           0u
#define OS_TMR_EN                 0u
```

各修改的作用如下：

- `OS_TICKS_PER_SEC = 1000`：系统节拍为 1 ms，`OSTimeDly(1000)` 即延时约 1 s。
- `OS_APP_HOOKS_EN = 0`：关闭应用钩子，避免链接时提示多个 `App_xxxHook()` 未实现。
- `OS_TASK_STAT_EN = 0`：关闭统计任务，减少任务栈和 RAM 占用。
- `OS_TMR_EN = 0`：本实验不使用软件定时器，关闭定时器任务。
- `OS_MAX_TASKS = 10`：满足 LED、串口/传感器、空闲任务等需求。

新版 ARMv7-M 移植层使用 BASEPRI 管理内核可屏蔽中断阈值，因此必须在 `Config/app_cfg.h` 中加入：

```c
#define CPU_CFG_NVIC_PRIO_BITS          4u
#define CPU_CFG_KA_IPL_BOUNDARY         4u
```

STM32F103 实现 4 位中断优先级，高 4 位有效。`CPU_CFG_KA_IPL_BOUNDARY` 设置为 4 后，内核临界区会屏蔽相应优先级范围的中断。CubeMX 生成的外设中断通常使用较低逻辑优先级，本实验没有在中断中调用复杂的 uC/OS-II 服务。

## 3.5 PendSV、SysTick 与任务节拍

Cortex-M3 移植层中：

- PendSV 用于任务上下文切换；
- SysTick 用于产生 uC/OS-II 时钟节拍；
- `OS_CPU_PendSVHandler()` 和 `OS_CPU_SysTickHandler()` 由移植层提供。

CubeMX 生成的启动文件中，`PendSV_Handler` 和 `SysTick_Handler` 是弱定义函数。需要在 `Core/Src/stm32f1xx_it.c` 中把中断入口接到移植层。

包含头文件：

```c
/* USER CODE BEGIN Includes */
#include "ucos_ii.h"
/* USER CODE END Includes */
```

PendSV 中断：

```c
void PendSV_Handler(void)
{
    /* USER CODE BEGIN PendSV_IRQn 0 */
    OS_CPU_PendSVHandler();
    /* USER CODE END PendSV_IRQn 0 */
}
```

SysTick 中断：

```c
void SysTick_Handler(void)
{
    /* USER CODE BEGIN SysTick_IRQn 0 */
    OS_CPU_SysTickHandler();
    /* USER CODE END SysTick_IRQn 0 */

    HAL_IncTick();
}
```

移植层注释说明 `OS_CPU_SysTickInitFreq()` 应在 `OSStart()` 之后调用。本工程在优先级最高的应用任务 `TaskLED1` 第一次运行时初始化一次节拍：

```c
static void TaskLED1(void *p_arg)
{
    static uint8_t tick_started = 0u;
    (void)p_arg;

    if (tick_started == 0u)
    {
        OS_CPU_SysTickInitFreq(SystemCoreClock);
        tick_started = 1u;
    }

    while (1)
    {
        BSP_LED_Toggle(BSP_LED1);
        OSTimeDlyHMSM(0u, 0u, 1u, 0u);
    }
}
```

## 3.6 三个任务的实现

任务优先级和栈大小在 `App/app_config.h` 中定义：

```c
#define APP_TASK_LED1_PRIO              5u
#define APP_TASK_LED2_PRIO              6u
#define APP_TASK3_PRIO                  7u

#define APP_TASK_LED_STK_SIZE           128u
#define APP_TASK3_STK_SIZE              384u
```

任务创建代码位于 `App/app_tasks.c`：

```c
void App_TasksCreate(void)
{
    BSP_LED_Init();
    BSP_USART_Init();

    OSTaskCreate(TaskLED1, (void *)0,
                 &s_task_led1_stk[APP_TASK_LED_STK_SIZE - 1u],
                 APP_TASK_LED1_PRIO);

    OSTaskCreate(TaskLED2, (void *)0,
                 &s_task_led2_stk[APP_TASK_LED_STK_SIZE - 1u],
                 APP_TASK_LED2_PRIO);

    OSTaskCreate(Task3, (void *)0,
                 &s_task3_stk[APP_TASK3_STK_SIZE - 1u],
                 APP_TASK3_PRIO);
}
```

LED2 和 hello 任务的基本逻辑为：

```c
static void TaskLED2(void *p_arg)
{
    (void)p_arg;
    while (1)
    {
        BSP_LED_Toggle(BSP_LED2);
        OSTimeDlyHMSM(0u, 0u, 3u, 0u);
    }
}

static void Task3(void *p_arg)
{
    (void)p_arg;
    while (1)
    {
        printf("hello uc/OS! 欢迎来到RTOS多任务环境！\r\n");
        OSTimeDlyHMSM(0u, 0u, 2u, 0u);
    }
}
```

`main.c` 的 USER CODE 2 区域启动内核：

```c
OSInit();
App_TasksCreate();
OSStart();
```

`OSStart()` 启动多任务调度后不会返回，因此业务逻辑不能继续写在 `main()` 后面的裸机 `while (1)` 中。

## 3.7 printf 串口重定向与 MicroLIB

`App/bsp_usart.c` 中实现 `fputc()`：

```c
int fputc(int ch, FILE *f)
{
    (void)f;
    HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1u, 0xFFFFu);
    return ch;
}
```

Keil 中必须在 **Options for Target → Target** 选项卡勾选 **Use MicroLIB**。如果不使用 MicroLIB，标准 C 库的 `printf` 可能进入半主机机制，执行调试器相关指令；脱机运行或未正确连接调试器时可能触发 HardFault，导致所有任务停止。

这也说明一个容易误解的问题：uC/OS-II 的任务独立是指任务栈、TCB 和运行状态独立，并不是每个任务拥有一个独立 CPU。单核上某个任务进入硬件异常或死循环后，调度器同样可能无法继续运行。

## 3.8 任务一预期现象

下载程序后：

- LED1 约每 1 s 翻转一次，即亮 1 s、灭 1 s；
- LED2 约每 3 s 翻转一次；
- 串口助手每 2 s 收到一行：

```text
hello uc/OS! 欢迎来到RTOS多任务环境！
```

若三个周期存在轻微抖动，主要来自中断、任务切换和系统节拍粒度；本实验配置为 1 ms tick，对 LED 和串口输出已经足够。

---

## 四、任务二：I2C 协议与 AHT20 数据采集

## 4.1 I2C 总线协议

I2C 是一种同步、半双工、两线制串行总线，只需要 SCL 时钟线和 SDA 数据线，并要求主从设备共地。SCL 和 SDA 均为开漏输出，外部通过上拉电阻拉到高电平；任何一个器件都可以把总线拉低，这也是线与、仲裁和时钟拉伸的电气基础。

基本时序规则如下：

1. 空闲时 SCL、SDA 均为高电平。
2. 起始条件：SCL 为高电平时，SDA 由高变低。
3. 停止条件：SCL 为高电平时，SDA 由低变高。
4. 数据位在 SCL 高电平期间必须保持稳定，只有 SCL 低电平时才允许改变 SDA。
5. 每个字节长度为 8 位，高位先行。
6. 接收方在第 9 个 SCL 周期拉低 SDA 表示 ACK；保持高电平表示 NACK。
7. 主机提供 SCL，但从机可以通过拉低 SCL 实现时钟拉伸。

一次典型写操作格式为：

```text
START | 从机地址+W | ACK | 数据字节1 | ACK | ... | STOP
```

读操作格式为：

```text
START | 从机地址+R | ACK | 数据字节1 | ACK | ... | NACK | STOP
```

## 4.2 软件 I2C 与硬件 I2C

软件 I2C 和硬件 I2C 的协议波形相同，区别在于时序由谁产生。

| 对比项 | 软件 I2C（模拟 I2C） | 硬件 I2C |
|---|---|---|
| 实现方式 | 用普通 GPIO 手动控制 SCL、SDA 电平并延时 | 使用 STM32 内置 I2C 外设，由硬件产生时序 |
| 引脚限制 | 任意 GPIO 均可模拟 | 必须使用芯片规定的复用引脚 |
| CPU 占用 | 每个电平翻转和延时都由 CPU 完成 | 硬件自动移位、产生起始/停止和应答，CPU 干预较少 |
| 速率精度 | 受延时函数、中断和编译优化影响 | 由外设时钟和波特率寄存器控制，时序较精确 |
| 移植难度 | 不依赖特定 I2C 外设，逻辑直观，便于观察和调试 | 需要配置 GPIO 复用、I2C 时序、中断或 DMA，F1 系列存在 BUSY 等勘误风险 |
| 多主机与仲裁 | 通常需要软件额外处理 | 外设可支持硬件仲裁、时钟拉伸和错误标志 |
| 适用场景 | 低速传感器、引脚受限、教学演示、故障排查 | 高速通信、多字节传输、低 CPU 占用或 DMA 传输 |

本实验同时提供两种实现：

- `bsp_i2c_soft.c`：PB6/PB7 开漏 GPIO 模拟 I2C；
- `aht20_port_hard.c`：基于 HAL I2C1 的硬件实现。

两种方式向上层 `aht20.c` 提供相同的 `AHT20_PortWrite()` 和 `AHT20_PortRead()` 接口，因此传感器协议解析代码不需要随总线实现而改变。

## 4.3 AHT20 地址、状态字与命令

AHT20 采用标准 I2C 接口，7 位从机地址为：

```text
0x38
```

地址后最低位为读写方向位，因此总线上的 8 位地址字节为：

| 操作 | 7 位地址 | R/W# | 总线字节 |
|---|---:|---:|---:|
| 写 | `0x38` | 0 | `0x70` |
| 读 | `0x38` | 1 | `0x71` |

常用命令如下：

| 命令 | 字节序列 | 含义 |
|---|---|---|
| 读状态字 | `0x71` | 读取 1 字节状态 |
| 初始化/校准 | `0xBE 0x08 0x00` | 初始化并使能校准 |
| 触发测量 | `0xAC 0x33 0x00` | 启动一次温湿度测量 |
| 软复位 | `0xBA` | 复位传感器 |

状态字中重点关注：

- Bit7：Busy 位，`1` 表示正在测量，`0` 表示测量完成；
- Bit3：校准使能位，`1` 表示已完成校准。

数据手册给出的采集流程为：

1. 上电后等待至少 40 ms。
2. 发送 `0x71` 读取状态字，检查 Bit3。
3. 若校准位不为 1，发送 `0xBE 0x08 0x00`，等待约 10 ms。
4. 发送 `0xAC 0x33 0x00` 触发测量。
5. 等待至少 80 ms，或查询 Bit7 是否清零。
6. 连续读取 7 字节：状态字、5 字节温湿度数据和 1 字节 CRC。
7. 按 20 位原始值换算温度和湿度。

## 4.4 温湿度数据换算

AHT20 返回的数据排列为：

```text
byte0 = Status
byte1 = 湿度高 8 位
byte2 = 湿度中 8 位
byte3[7:4] = 湿度低 4 位
byte3[3:0] = 温度高 4 位
byte4 = 温度中 8 位
byte5 = 温度低 8 位
byte6 = CRC8
```

湿度原始值：

```text
S_RH = (byte1 << 12) | (byte2 << 4) | (byte3 >> 4)
RH   = S_RH / 2^20 × 100%
```

温度原始值：

```text
S_T = ((byte3 & 0x0F) << 16) | (byte4 << 8) | byte5
T   = S_T / 2^20 × 200 - 50
```

其中 `2^20 = 1048576`。CRC8 初始值为 `0xFF`，多项式为：

```text
CRC[7:0] = 1 + x^4 + x^5 + x^8
```

对应代码中的异或多项式为 `0x31`。本实验对前 6 字节计算 CRC，并与第 7 字节比较。

## 4.5 软件 I2C 驱动实现

软件 I2C 将 SCL、SDA 配置为开漏输出。输出高电平时实际上是释放总线，此时仍可通过输入数据寄存器读取 SDA 的真实电平，因此不需要在发送和接收之间反复切换 GPIO 方向。

起始和停止条件代码如下：

```c
void SoftI2C_Start(void)
{
    SDA_H();
    SCL_H();
    i2c_delay();

    SDA_L();   /* SCL 高电平时 SDA 下降：START */
    i2c_delay();

    SCL_L();
    i2c_delay();
}

void SoftI2C_Stop(void)
{
    SDA_L();
    i2c_delay();

    scl_high_and_wait();

    SDA_H();   /* SCL 高电平时 SDA 上升：STOP */
    i2c_delay();
}
```

等待从机应答时，主机释放 SDA，在第 9 个时钟读取电平：

```c
uint8_t SoftI2C_WaitAck(void)
{
    uint8_t ack;

    SCL_L();
    SDA_H();
    i2c_delay();
    scl_high_and_wait();

    ack = (SDA_READ() == GPIO_PIN_RESET) ? SOFT_I2C_OK
                                         : SOFT_I2C_ERR_NACK;

    SCL_L();
    i2c_delay();
    SDA_H();
    return ack;
}
```

为了避免延时函数依赖中断和 `HAL_GetTick()`，软件 I2C 使用 DWT 周期计数器产生约 5 μs 的半周期延时，对应约 100 kHz SCL。驱动还在 SCL 拉高后等待 SCL 实际变高，以兼容从机时钟拉伸。

## 4.6 硬件 I2C 实现

在 CubeMX 启用 I2C1 后，硬件端口适配层直接调用 HAL 接口：

```c
uint8_t AHT20_PortWrite(uint8_t addr7,
                        const uint8_t *data,
                        uint16_t len)
{
    if (HAL_I2C_Master_Transmit(&hi2c1,
                                (uint16_t)(addr7 << 1),
                                (uint8_t *)data,
                                len, 100u) != HAL_OK)
    {
        return 1u;
    }
    return 0u;
}

uint8_t AHT20_PortRead(uint8_t addr7,
                       uint8_t *data,
                       uint16_t len)
{
    if (HAL_I2C_Master_Receive(&hi2c1,
                               (uint16_t)(addr7 << 1),
                               data, len, 100u) != HAL_OK)
    {
        return 1u;
    }
    return 0u;
}
```

HAL 的地址参数为 8 位地址，因此传入 `0x38 << 1`。切换软件/硬件实现时，只需修改 `app_config.h`：

```c
#define AHT20_BUS_SOFT   0
#define AHT20_BUS_HARD   1

#define AHT20_BUS_TYPE   AHT20_BUS_SOFT
```

`aht20_port_soft.c` 和 `aht20_port_hard.c` 均使用条件编译，可同时加入 Keil 工程。

## 4.7 多任务环境下的采集任务

在任务一工程中，将 `APP_TASK3_MODE` 设置为 `APP_TASK3_MODE_AHT20`。Task3 初始化 AHT20，然后周期性采集：

```c
static void Task3(void *p_arg)
{
    float temperature;
    float humidity;
    uint8_t result;
    INT32U cycle_start;
    INT32U elapsed;

    (void)p_arg;

    while (AHT20_Init() != AHT20_OK)
    {
        printf("AHT20 init failed, retry in 2s.\r\n");
        OSTimeDlyHMSM(0u, 0u, 2u, 0u);
    }

    while (1)
    {
        cycle_start = OSTimeGet();
        result = AHT20_Read(&temperature, &humidity);

        if (result == AHT20_OK)
        {
            /* 使用整数方式打印两位小数，避免部分 MicroLIB 对 %f 支持差异 */
            int32_t t100 = (int32_t)(temperature * 100.0f + 0.5f);
            int32_t h100 = (int32_t)(humidity * 100.0f + 0.5f);

            printf("温度: %ld.%02ld C, 湿度: %ld.%02ld %%RH\r\n",
                   (long)(t100 / 100), (long)abs(t100 % 100),
                   (long)(h100 / 100), (long)abs(h100 % 100));
        }
        else
        {
            printf("AHT20 read error, code=%u\r\n", result);
        }

        elapsed = OSTimeGet() - cycle_start;
        if (elapsed < 2000u)
        {
            OSTimeDly((INT16U)(2000u - elapsed));
        }
        else
        {
            OSTimeDly(1u);
        }
    }
}
```

AHT20 测量需要等待约 80 ms。若采集后直接 `OSTimeDly(2000)`，实际周期会变成约 2.08 s。程序用 `OSTimeGet()` 统计本次采集耗时，并补偿剩余延时，使采集周期尽量接近 2 s。等待期间调用的是 uC/OS-II 延时函数，LED 任务仍可正常调度。

## 4.8 初始化阶段总线数据与时序分析

AHT20 初始化时，主机首先发送写地址 `0x70`，随后发送初始化命令和两个参数。完整写帧为：

| 时序段 | 字节 | 含义 | 应答 |
|---|---:|---|---|
| START | — | SCL 高电平时 SDA 下降 | — |
| 地址字节 | `0x70` | `0x38` 左移 1 位，写操作 | AHT20 拉低 SDA 应答 |
| 命令 | `0xBE` | 初始化/校准命令 | ACK |
| 参数 1 | `0x08` | 校准使能参数 | ACK |
| 参数 2 | `0x00` | 第二参数 | ACK |
| STOP | — | SCL 高电平时 SDA 上升 | — |

触发测量时发送：

```text
START + 0x70 + ACK + 0xAC + ACK + 0x33 + ACK + 0x00 + ACK + STOP
```

等待至少 80 ms 后，可读取状态和数据。若使用逻辑分析仪，应把通道 0 接 SCL、通道 1 接 SDA，采样率建议不低于 1 MHz，并设置 SCL 或 SDA 下降沿触发。解码时选择 I2C 协议，地址长度设置为 7 位。

下图为 `0x70` 写地址字节和第 9 个时钟 ACK 的协议示意图：

![I2C 起始、地址字节和 ACK 示意图](../Docs/i2c_start_address_ack.png)

实际示波器或逻辑分析仪截图请在上板后补充到此处：

```text
【实测截图位置 1：初始化写帧 0x70 0xBE 0x08 0x00】

【实测截图位置 2：测量命令帧 0x70 0xAC 0x33 0x00】

【实测截图位置 3：温湿度读取帧 0x71 及返回数据】
```

观察波形时应重点确认：

1. START 和 STOP 是否满足“SCL 高电平期间 SDA 跳变”；
2. SDA 是否在 SCL 高电平期间保持稳定；
3. 每个字节是否为 8 个 SCL 脉冲，且高位在前；
4. 第 9 个时钟 SDA 是否被从机拉低；
5. SCL 频率是否约为 100 kHz，即周期约 10 μs；
6. 地址解码是否显示为 `0x38 W`，而不是 `0x70` 被误认为 7 位地址。

---

## 五、串口输出与测试记录

### 5.1 hello 多任务模式

预期串口每 2 s 输出：

```text
hello uc/OS! 欢迎来到RTOS多任务环境！
hello uc/OS! 欢迎来到RTOS多任务环境！
```

同时 PC13 以 1 s 周期翻转，PB0 以 3 s 周期翻转。

### 5.2 AHT20 采集模式

预期输出格式：

```text
AHT20 RTOS acquisition task started.
AHT20 initialized, address 7-bit = 0x38.
温度: 25.36 C, 湿度: 48.21 %RH, tick=... ms
温度: 25.40 C, 湿度: 48.18 %RH, tick=... ms
```

对传感器呼气时，湿度应在短时间内明显上升，温度也可能有小幅变化。若返回 CRC 错误，应检查上拉、线长、电源噪声和读取时序；若持续 NACK，应重点检查 SCL/SDA 接线、地址和供电。

### 5.3 上板实测记录表

| 测试项 | 预期结果 | 实测结果 |
|---|---|---|
| LED1 周期 | 1 s 翻转 | 待填写 |
| LED2 周期 | 3 s 翻转 | 待填写 |
| Task3 hello 周期 | 2 s | 待填写 |
| 串口波特率 | 115200 8N1 | 待填写 |
| AHT20 地址 | `0x38`，写 `0x70`/读 `0x71` | 待填写 |
| 初始化命令 | `BE 08 00` | 待填写 |
| 测量命令 | `AC 33 00` | 待填写 |
| 温湿度周期 | 约 2 s | 待填写 |
| LED 任务是否受采集延时影响 | 不应明显停摆 | 待填写 |

---

## 六、常见问题与排查

### 6.1 编译提示 `CPU_CFG_KA_IPL_BOUNDARY not defined`

原因是新版 uC/OS-II ARMv7-M 移植层要求在 `app_cfg.h` 中定义中断优先级位数和内核阈值。确认以下两个宏存在，并且 Keil Include Paths 包含 `Config` 目录：

```c
#define CPU_CFG_NVIC_PRIO_BITS  4u
#define CPU_CFG_KA_IPL_BOUNDARY 4u
```

### 6.2 链接提示应用钩子函数未定义

将 `OS_APP_HOOKS_EN` 改为 `0`，或按移植层要求实现相应钩子函数。本实验选择关闭应用钩子。

### 6.3 加入所有内核 C 文件后出现重复定义

`ucos_ii.c` 已经包含 `os_core.c`、`os_task.c` 等文件。Keil 中只添加 `ucos_ii.c` 和 `os_dbg_r.c`，不要重复添加被包含的 `.c` 文件。

### 6.4 下载后 LED 不闪、串口无输出

优先检查：

1. 是否勾选 Use MicroLIB；
2. `PendSV_Handler` 是否调用 `OS_CPU_PendSVHandler()`；
3. `SysTick_Handler` 是否调用 `OS_CPU_SysTickHandler()`；
4. 是否在任务启动后调用 `OS_CPU_SysTickInitFreq(SystemCoreClock)`；
5. 启动文件、芯片型号和下载算法是否与 STM32F103C8T6 一致。

### 6.5 AHT20 无应答

使用逻辑分析仪或示波器检查 SCL/SDA 波形。软件 I2C 无应答时常见原因包括：

- SCL、SDA 接反；
- 缺少上拉电阻或上拉电阻过大；
- 传感器未共地或供电不稳定；
- GPIO 未配置为开漏；
- 延时过短导致时序超过传感器支持范围；
- 模块实际地址不是 `0x38`。

### 6.6 中文串口乱码

本工程应用源码按 GBK 编码保存，串口助手应选择 GBK/ANSI。若使用 UTF-8 编译和显示环境，则将源文件另存为 UTF-8，并把串口助手编码切换为 UTF-8。

---

## 七、实验总结

本次实验完成了两部分内容。第一部分是把 uC/OS-II 移植到 STM32F103，理解了内核源码、处理器移植层和配置文件之间的关系，并通过三个周期任务验证任务调度。与裸机延时不同，`OSTimeDly()` 会让任务进入等待状态并把 CPU 让给其他任务，因此 LED 翻转和串口输出可以按各自周期并发运行。

第二部分是 I2C 协议和 AHT20 采集。通过软件模拟起始、停止、发送字节、等待 ACK 和读取字节，对 I2C 的“开漏 + 上拉”“高电平期间数据稳定”“第 9 个时钟应答”等规则有了更具体的认识。AHT20 的 7 位地址是 `0x38`，初始化阶段发送 `0xBE 0x08 0x00`，测量阶段发送 `0xAC 0x33 0x00`，测量完成后读取状态、湿度、温度和 CRC 数据。

在 RTOS 中接入传感器后，采集函数的等待时间应使用操作系统延时，而不是阻塞式空转延时；同时需要考虑采集耗时补偿、串口格式化栈消耗、I2C 总线错误重试和多任务共享外设等问题。本工程将软件 I2C 与硬件 I2C 封装为相同端口接口，后续若更换传感器或总线实现，可以尽量减少任务层代码改动。

---

## 八、参考资料

1. Silicon Labs 官方 uC-OS2 源码：<https://github.com/SiliconLabs/uC-OS2>
2. Micrium《µC/OS-II for ARM Cortex-M3》应用笔记：<https://users.ece.utexas.edu/~valvano/EE345M/Micrium-ARM-uCOS-II-Cortex-M3.pdf>
3. STM32F103C8T6 移植 uC/OS-II 与 AHT20 实践记录：<https://blog.csdn.net/2401_89803502/article/details/172261406>
4. STM32F103C8T6 基于 HAL 库移植 uC/OS-III 详细过程：<https://blog.csdn.net/weixin_43116606/article/details/105532222>
5. uC/OS 移植相关踩坑总结：<https://blog.csdn.net/qq_45659777/article/details/121570886>
6. 奥松电子 AHT20 产品规格书：<https://www.aosong.com/userfiles/files/media/AHT20产品规格书(中文版)%20B4-0921.pdf>
7. AHT20 I2C 采集示例：<https://blog.csdn.net/qq_43279579/article/details/111597278>

---

## 九、提交前检查清单

- [ ] 使用 Keil 实际编译，修正本机 HAL 库版本差异。
- [ ] 下载到开发板，确认两个 LED 和串口输出符合预期。
- [ ] 接入 AHT20，分别验证软件 I2C 和硬件 I2C 模式。
- [ ] 补充示波器/逻辑分析仪截图和实际串口截图。
- [ ] 将完整工程提交到 GitHub，并确认仓库包含源码、README、报告和 AI 对话记录。
- [ ] 将工程打包为 ZIP，与报告 Markdown、PDF、博客地址一起提交到学习通。
