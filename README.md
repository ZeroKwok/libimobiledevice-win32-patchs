# libimobiledevice-win32-patchs

这是一个基于 [libimobiledevice](https://github.com/libimobiledevice) 官方仓库的 win32 补丁集合，允许官方原版代码可以在 CMake & MSVC 环境下通过编译。

**注意：**

本仓库仅做 MSVC 环境兼容的相关操作, 确保应用补丁后可以正确通过编译以及正常的运行主要功能，而不会修改来自上游的问题。

第一版补丁自 vcpkg 的相关 ports 修改而来。

## 补丁支持状态

Update to 2026-12-14 1239

```md
# idevicerestore
  - 1e04e19(2026-12-03 09:47:42)
  - Silence compiler warnings
# libimobiledevice
  - 0d84d1c(2026-12-08 04:31:50)
  - afc: Propagate packet send errors to callers
# libimobiledevice-glue
  - 864943c(2026-11-27 00:15:46)
  - socket: Initialize Winsock before opening a socket
# libirecovery
  - d767ca5(2026-11-25 15:26:52)
  - Windows: Don't use dllimport; only apply dllexport to DLL objects
# libplist
  - 978fe42(2026-12-08 00:58:59)
  - bplist: include the input size in the parsed node limit
# libtatsu
  - 5d31f58(2026-12-11 04:19:42)
  - tss: Enable TLS verification by default, add tss_set_ssl_verify()
# libusbmuxd
  - 9e277ff(2026-11-25 17:36:37)
  - tools: Fix -Wsign-compare warnings from FD_SET on Windows
```

## 构建需要

- 安装最新的 vcpkg
- git bash
- rsync
- CMake 3.20 and later (支持 CMakePresets.json)
- Visual Studio 2019 and later

## 构建步骤

1. **克隆仓库并应用补丁：**

```bash
git clone --recursive https://github.com/ZeroKwok/libimobiledevice-win32-patchs.git
cd libimobiledevice-win32-patchs
./patch.sh # entry y
```

2. **安装依赖:**

```bash
vcpkg install
```

3. **配置 vcpkg 位置：**

创建 `CMakeUserPresets.json` 文件（不在版本控制中），内容如下：

```json
{
    "version": 2,
    "configurePresets": [
        {
            "name": "msvc14.2-x86-user",
            "inherits": "msvc14.2-x86",
            "environment": {
                "VCPKG_ROOT": "你的vcpkg路径"
            }
        }
    ]
}
```

4. **使用 CMake Presets 构建：**

```bash
mkdir build -p
cmake --preset=msvc14.2-x86-user -B build .
cmake --build   build --config RelWithDebInfo
cmake --install build --config RelWithDebInfo 
```

**说明：**

- `vcpkg.json` 定义了项目依赖，使用 vcpkg 清单模式自动安装依赖
- `CMakePresets.json` 提供了标准的构建配置
- `CMakeUserPresets.json` 用于配置本地 vcpkg 路径，不会被提交到版本控制
