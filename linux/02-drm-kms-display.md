# 02 · Linux 图形显示：DRM/KMS、设备节点和 HDMI

日期：2026-12-11  
实验设备：Raspberry Pi 5，HDMI LCD 640×480（支持 75 Hz 模式）

## 1. 先分清控制流和像素流

```mermaid
flowchart TD
  subgraph CTL[控制流：配置显示]
    A[C++ 程序] --> B[libdrm]
    B --> C["/dev/dri/card1"]
    C --> D[Linux 内核 DRM/KMS]
    D --> E[VC4 显示驱动]
  end
  subgraph PIX[硬件像素数据流]
    F[CPU 或 GPU 绘制] --> G[内存帧缓冲区]
    G --> H[显示控制器扫描输出]
    H --> I[HDMI 编码]
    I --> J[LCD]
  end
  E -. 设置缓冲区、模式和输出路由 .-> H
```

DRM（Direct Rendering Manager）是 Linux 内核的图形设备管理子系统。KMS（Kernel Mode Setting）是其中负责显示模式、显示管线配置的部分。libdrm 是用户空间的 C 库，封装了相应的内核接口。

电子钟程序决定画面内容，配置硬件读取哪块缓冲区、使用何种分辨率和刷新率。一旦显示管线配置完成，控制器自动重复扫描缓冲区，CPU 不需要每秒重复绘制 75 次；内容改变时再重绘即可。

## 2. 树莓派上的 card0 和 card1

本机实测：

| 节点 | 内核驱动 | 作用 |
| --- | --- | --- |
| /dev/dri/card0 | v3d | GPU 图形渲染设备 |
| /dev/dri/card1 | vc4-drm | 显示管理设备，管理两个 HDMI 连接器 |

card 编号是运行时设备节点编号，不是 HDMI 接口编号；其他 Linux 设备、内核版本甚至设备初始化顺序可能改变编号。应查询真实能力，而非把编号当成硬件固定身份。

一个 DRM 设备可以包含多个显示连接器、编码器、CRTC、图层和缓冲区。注意：普通串口、GPIO、触摸输入等并非 DRM 的管理范围。

## 3. 打开设备不是把整个文件读入内存

```cpp
#include <fcntl.h>  // open、O_RDWR
#include <unistd.h> // close

int fd = open("/dev/dri/card1", O_RDWR);
if (fd < 0) {
    perror("open");
    return 1;
}
// 使用 fd 调用设备相关接口
close(fd);
```

`fd` 是文件描述符，内核用它识别这次打开的设备。设备节点与普通文本文件不同：打开它是获得访问设备驱动的入口，后续 libdrm 可通过 ioctl 请求查询或配置硬件。

`O_RDWR` 表示以读写模式打开，并不自动画图或输出信号。打开失败时返回 -1，先检查再使用；使用结束后关闭。

如何自行查找 API：`apropos open`、`man 2 open`、`man 2 close`。头文件是根据所需函数的声明来选，而不是所有显示设备必须引用这些头文件。

## 4. 为什么要安装 libdrm-dev

系统已经具备用于显示的 DRM 内核驱动和 libdrm 运行库。开发包另包含编译 C/C++ 所需的头文件、链接信息和开发资源。

```bash
sudo apt install libdrm-dev
pkg-config --modversion libdrm
g++ display.cpp -o display $(pkg-config --cflags --libs libdrm)
```

实机安装后查询到 libdrm 2.4.134。

## 5. 查询显示资源

```cpp
#include <xf86drm.h>
#include <xf86drmMode.h>

drmModeRes* res = drmModeGetResources(fd);
if (res != nullptr) {
    std::cout << res->count_connectors << std::endl;
    drmModeFreeResources(res);
}
```

先调用函数获取指针，再判断是否为空；只有成功才能访问 `res->...`。释放资源使用对应的 `drmModeFreeResources`。

实机验证：程序编译通过并输出 2。这个值表示 **设备包含两个连接器**，不表示接了两台屏幕，也不表示当前连接的是第二个连接器。

## 6. 自动识别实际连接的显示器（下一步）

必须先查询所有连接器，不能将物理接口数量写死，也不能只检查某个固定 ID。

- `res->count_connectors`：连接器总数，作为遍历次数。
- `res->connectors[i]`：第 i 个连接器的实际 ID，不是数组下标本身。
- `drmModeGetConnector(fd, res->connectors[i])`：查询连接器详细信息；先检查返回指针。
- `connector->connection == DRM_MODE_CONNECTED`：已连接。
- `connector->count_modes`、`connector->modes[i]`：读取可用显示模式。
- `drmModeFreeConnector(connector)`：释放每次获得的连接器信息。

两个 HDMI 接口的连接状态可以组成四种情况：都不接、只接第一个、只接第二个、两个都接。遍历并过滤在线连接器正是可移植程序的思路。

接线从第一个口切到第二个口后，系统实测 HDMI-A-1 从 connected 变为 disconnected，HDMI-A-2 变为 connected，而两者始终属于 card1。资源查询已经验证，程序自行识别连接器是下一项练习。

## 7. 后续路线

1. 自动枚举接口并检查模式，避免依赖固定的 card 编号。
2. 学习 CRTC、plane 和 framebuffer。
3. 先通过 CPU 填充像素缓冲区，显示纯色、矩形，再绘制动态时钟。
4. 后续将绘制后端迭代为 EGL/OpenGL ES GPU 渲染。无 HDMI 时可另做内存帧预览，但不能替代实体 HDMI 验证。

## 复习问题

1. DRM、KMS、libdrm、card1 各是什么？
2. 为什么打开 card1 后需要把 fd 传给 drmModeGetResources？
3. 为什么 count_connectors 输出 2 不代表有两台在线屏幕？
4. CPU 只重绘一次，为什么屏幕可以连续刷新？
5. 如何让代码不依赖具体设备的卡编号和 HDMI 端口数量？

## 参考文档

- [Linux DRM userspace API](https://docs.kernel.org/gpu/drm-uapi.html)
- [Raspberry Pi OS documentation](https://www.raspberrypi.com/documentation/computers/os.html)
