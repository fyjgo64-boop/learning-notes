# 技术学习笔记

这里记录项目实践中真正理解的知识，尤其整理容易忘记的原理、API、代码思路、实际验证结果与复习问题。笔记与项目源码分离，按主题增量维护，不直接复制聊天记录。

## Linux / 树莓派 5 · ClockLink

### 当前独立学习进度（优先复习）

- [00 当前学习进度、下一步练习与项目路线](linux/00-clocklink-learning-checkpoint.md)
- [01 时间戳、日历算法与整秒刷新](linux/01-time-and-clock.md)
- [02 DRM/KMS 显示管线与 HDMI 自动识别](linux/02-drm-kms-display.md)
- [03 HDMI 的 EDID、DDC 与模式资源管理](linux/03-hdmi-edid-mode-discovery.md)

目前亲自编写的程序已推进到 DRM 连接器状态与模式枚举。下一步是用 vector 保存模式并选择活动显示管线，再进入 framebuffer。

### 高级应用：项目预期与节点探索（非学习完成清单）

以下记录独立原型的设计理由、技术路线、可验证结果，以及尚未验收的部分。今天的应用实现不算作本人已经学习或编写完的模块。

- [04 Framebuffer、KMS 双缓冲与三维动画](linux/04-framebuffer-and-3d-rendering.md)
- [05 触摸事件、状态机与闹钟](linux/05-touch-state-and-alarm.md)
- [06 网络音频与 PCM 流式传输](linux/06-network-audio-and-streams.md)
- [07 原生音乐界面与拼音键盘](linux/07-music-bridge-and-ime.md)

## 记笔记的规则

- 从问题和原理出发，再连接到实际代码。
- 区分已验证、理论解释和未完成的下一步。
- 每章保留能够独立回忆的复习问题。
- 不保存个人聊天、账号凭据、设备访问密钥及其他隐私信息。

## 神经网络 · 手算复习

- [01 把自己当成机器：神经网络的信息怎么走](neural-networks/01-information-flow.md)


## 8086 汇编与接口

- [8086 与 8088：EU、BIU 与偶地址读字](assembly/03-8086-8088-bus.md)

- [8086：从按键到屏幕回显](assembly/01-8086-dos-console.md)：DOS 调用、压栈返回、寄存器分工、显存与 I/O 端口。


## 微波技术

- [矩形波导截止与 HFSS 对照](microwave/01-waveguide-cutoff.md)：TE₁₀ 横截面、5/10 GHz 对照、圆波导模式与网格验证。
- [史密斯圆图与二螺钉调配](microwave/02-two-screw-smith-chart.md)：归一化导纳、辅助圆极坐标推导、90° 走线与完整手算。

## 数字信号处理

- [FIR 抽头、延迟与乘加](dsp/01-fir-taps.md)：用三抽头滑动平均读懂流图。

- [PSKLab：逐拍卷积与 BPSK 通带混频](dsp/02-psklab-fir-bpsk.md)：真实系数、群延时、载波采样及接收机下一步。

## 数字与模拟 IC

- [CMOS NAND 与共源级：从电路图到验证](ic/01-circuit-reasoning.md)：开关网络、偏置自洽、小信号和版图检查。

- [8086 双字加法：CWD、ADD 和 ADC](assembly/02-8086-multiword-add.md)


## 嵌入式固件

- [ClockLink STM32：固件传输、启动与断电恢复](embedded/01-clocklink-stm32-ota.md)
