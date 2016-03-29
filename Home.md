## 关于此项目

RaspberryPi3_OS 是一个将 MIPS 模拟器中的修改版 JOS 操作系统移植到 ARM AArch64 指令集树莓派 3B 型设备上的教学实践项目。

## 开发环境

* Ubuntu Desktop 14.04 x86
* GNU based build toolchain
* Raspberry Pi 3B (with ARMv8 BCM2837 SoC)

## 文档目录

* 准备工作
  * [部署交叉编译环境](https://github.com/Yradex/RaspberryPi3_OS/wiki/%E9%83%A8%E7%BD%B2%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91%E7%8E%AF%E5%A2%83)
  * [树莓派 3 UART 及 GPIO 针脚定义]
(https://github.com/Yradex/RaspberryPi3_OS/wiki/%E6%A0%91%E8%8E%93%E6%B4%BE-3-UART-%E5%8F%8A-GPIO-%E9%92%88%E8%84%9A%E5%AE%9A%E4%B9%89)
* 内核、Boot 和 printf
  * [树莓派 3 启动过程概述](https://github.com/Yradex/RaspberryPi3_OS/wiki/%E6%A0%91%E8%8E%93%E6%B4%BE-3-%E5%90%AF%E5%8A%A8%E8%BF%87%E7%A8%8B%E6%A6%82%E8%BF%B0)
  * [启动部分汇编代码解析](https://github.com/Yradex/RaspberryPi3_OS/wiki/%E5%90%AF%E5%8A%A8%E9%83%A8%E5%88%86%E6%B1%87%E7%BC%96%E4%BB%A3%E7%A0%81%E8%A7%A3%E6%9E%90)
  * [标准系统函数部分解析](https://github.com/Yradex/RaspberryPi3_OS/wiki/%E6%A0%87%E5%87%86%E7%B3%BB%E7%BB%9F%E5%87%BD%E6%95%B0%E9%83%A8%E5%88%86%E8%A7%A3%E6%9E%90)
  * [UART 及 GPIO 底层部分解析](https://github.com/Yradex/RaspberryPi3_OS/wiki/UART-%E5%8F%8A-GPIO-%E5%BA%95%E5%B1%82%E9%83%A8%E5%88%86%E8%A7%A3%E6%9E%90)
  * [标准输出部分解析](https://github.com/Yradex/RaspberryPi3_OS/wiki/%E6%A0%87%E5%87%86%E8%BE%93%E5%87%BA%E9%83%A8%E5%88%86%E8%A7%A3%E6%9E%90)
* 内存管理
* 进程与异常
* 系统调用与 fork
* 文件系统
* 管道与 Shell