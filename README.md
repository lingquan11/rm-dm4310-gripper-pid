# 夹爪DM4310的PID整定

![C](https://img.shields.io/badge/C-111111?style=flat-square) ![CAN 2](https://img.shields.io/badge/CAN_2-555555?style=flat-square)

控制的是达妙DM4310，走CAN2，电机ID是1。

| 项 | 内容 |
|---|---|
| 电机 | 达妙 DM4310 |
| 总线 | CAN2 |
| 电机 ID | 1 |
| 控制模式 | 速度位置模式（角度控制）：给目标角度和速度上限 |
| PID | 电机驱动器自带，经 CAN 改增益寄存器（0x19 到 0x1C） |
| 位置环 KP | 94 |
| 速度上限 | 4 rad/s |

用到队里BSP的DM_J4310.h、Motor.h、Task_Can.h、User_CAN.c，BSP不在仓库里。

## 文件

- `Gripper_Test.c`：测试任务本体，使能、给目标角度、自动开合、读写参数都在里面
- `Gripper_Test.h`：调试时要看的那些变量的声明
