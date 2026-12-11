# 03 · HDMI 的能力查询：EDID、DDC、模式列表与资源生命周期

日期：2026-12-11  
实验：Raspberry Pi 5 · ClockLink · C++ / libdrm（用户编写的查询程序）

## 1. 从需求反推系统接口

目标不是直接写死显示器分辨率，而是让程序自己发现当前硬件。先打开 DRM 设备、枚举连接器，判断连接状态，再查询已连接屏幕支持的模式。

```cpp
for (int i = 0; i < res->count_connectors; ++i) {
    drmModeConnector* conn =
        drmModeGetConnector(fd, res->connectors[i]);
    if (!conn) continue;
    if (conn->connection == DRM_MODE_CONNECTED) {
        for (int j = 0; j < conn->count_modes; ++j) {
            const auto& m = conn->modes[j];
            std::cout << m.hdisplay << 'x' << m.vdisplay
                      << " @ " << m.vrefresh << " Hz\n";
        }
    }
    drmModeFreeConnector(conn);
}
```

前提：已经打开适当的文件描述符，且 `res` 不为空。循环结束后还要调用 `drmModeFreeResources(res)` 与 `close(fd)`。

这叫一次性**遍历枚举**，不是持续轮询。轮询是定期重复查；面向热插拔的程序也可以等待系统事件，再重新查询。

| 实机查询输出 | 含义 |
| --- | --- |
| ID 35，Disconnected | 一个连接器未连接 |
| ID 44，Connected | 另一连接器已连接 |
| 640×480 @75 Hz、800×600 @75 Hz、640×480 @75 Hz | 该连接器报告的三条模式记录 |

不同记录可能有相同可见宽、高和名义刷新率，但时序参数或标志不同。不要只凭宽高认定两条记录等价。编号只是本次运行的例子，不能写死为长期硬件身份。两种单口接线均曾验证；双口同时连接、热插拔自动恢复尚待独立测试。

## 2. HDMI 里的三条不同路径

![HDMI 视频流、DDC 能力读取和热插拔检测](img/05-hdmi-edid.svg)

- **视频流**：显示控制器持续从 framebuffer 取像素，经过 HDMI 发送器到显示器。
- **DDC（Display Data Channel）**：显示源通过 I²C 通信读取接收端的 EDID（Extended Display Identification Data），其中含有显示器报告的显示能力和详细时序。
- **HPD（Hot Plug Detect）**：用于反馈插入、连接状态等，帮助驱动知道何时重新探测。

应用程序通常不需要自己处理 I²C 或解析 EDID；Linux 显示驱动完成探测、解析、筛选并向 libdrm 提供模式列表。DDC 不意味着每个视频帧都要重新读取 EDID。开机、热插拔和需要重新探测时可能读取；普通查询也可能取得已有数据。内核 GETCONNECTOR 文档明确区分强制探测与已有元数据；是否重新探测还与调用方式、权限和驱动有关。

## 3. 能力查询与实际设置不是同一件事

一条 `drmModeModeInfo` 包含的不只是 640×480，还包含显示有效区域、总周期、同步时序、像素时钟、标志等。当前实际模式需要查询 CRTC，不能只看 connector 的 modes 列表。

显示模式选择通常从有效候选（如 preferred 模式）开始，检查当前管线能否采用它，再调用 KMS 设置；不必每次切换分辨率都重新通过 DDC 读 EDID。像素映射仍取决于 framebuffer 尺寸、缩放、pitch 与显示时序是否正确。

## 4. 为什么用 vector 保存模式而不是保存裸指针？

![模式数组的资源生命周期及深复制](img/06-mode-ownership.svg)

`conn->modes` 属于 libdrm 返回的连接器对象；`drmModeFreeConnector(conn)` 后不能再访问。若后续要选择模式，应复制完整的值，而不是只保存去往该数组的指针。

```cpp
std::vector<drmModeModeInfo> modes;
if (conn) {
    if (conn->count_modes > 0) {
        modes.assign(conn->modes, conn->modes + conn->count_modes);
    }
    drmModeFreeConnector(conn);
}
// modes 仍属于自己，可以安全访问其元素。
```

固定数组适合长度编译期已知（例如 12 个月）；vector 适合运行时数量未知（不同显示器支持不同数量的模式）。它保持连续存储、自动管理内存，调用 `size()` 获取真实长度。扩容可能使既有元素指针/引用失效，因此也不要长期保存 vector 内部指针。

智能指针不是不推荐，而是 C 库资源需要专用释放函数。基础阶段手动获取及释放便于理解生命周期；正式 C++ 项目可用自定义删除器：

```cpp
using ConnectorPtr =
    std::unique_ptr<drmModeConnector, decltype(&drmModeFreeConnector)>;
ConnectorPtr conn(drmModeGetConnector(fd, id), drmModeFreeConnector);
if (conn) { /* 查询并复制数据 */ }
```

不能直接对 libdrm 资源使用默认 `delete`。判空的目的是避免无效访问，空指针不表示有资源待释放；某些释放 API 允许空指针，具体契约需查文档。

## 复习问题

1. 连接器 ID 为什么不能当数组下标? 为什么一次性 for 遍历不是轮询？
2. DDC、EDID、HPD 和真正的 HDMI 像素流有什么区别？
3. 切换分辨率时，为什么一般不必重新读取 EDID？
4. 两个模式都显示 640×480@75Hz，为何仍可能不同？
5. 为什么在释放 conn 前要复制 mode，而不是存 conn->modes 的地址？vector 在此处比固定数组有什么价值？
6. 如何使用自定义删除器，使提前 return 时也能释放资源？

参考：[Linux DRM UAPI（GETCONNECTOR）](https://docs.kernel.org/gpu/drm-uapi.html)、[DRM/KMS](https://docs.kernel.org/gpu/drm-kms.html)、[DRM mode-setting helpers](https://docs.kernel.org/gpu/drm-kms-helpers.html)。
