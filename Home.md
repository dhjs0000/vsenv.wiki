# VSenv Wiki

> **VSenv**（VS Code 离线实例管理器）  
> 版本：Beta 0.4.0  
> 协议：AGPL-3.0  
> 作者：[@dhjs0000](https://github.com/dhjs0000)

---

## 1. 项目简介

VSenv 允许你在 **同一台 Windows 电脑上创建、启动、停止和删除** 多个 **完全隔离** 的 VS Code 实例。  
每个实例拥有：

- 独立的 **用户数据目录**（`--user-data-dir`）  
- 独立的 **扩展目录**（`--extensions-dir`）  
- 可选 **沙箱/容器/WSB** 隔离  
- 可选 **硬件指纹随机化** 与 **网络隔离**

---

## 2. 快速上手

### 2.1 安装

1. 下载[最新 Release](https://github.com/dhjs0000/vsenv/releases/latest)。  
2. 解压到任意目录（建议 `C:\Tools\vsenv`）。  
3. 将 `vsenv.exe` 所在目录加入 `PATH`。

### 2.2 创建实例

```powershell
vsenv create work --lang cn
```

> 在 `%USERPROFILE%\.vsenv\work` 生成目录结构：  
> `vscode\`（放离线包）  
> `data\`（用户数据）  
> `extensions\`（扩展）

把离线 VS Code 压缩包解压到 `work\vscode\`，确保 `Code.exe` 存在。

### 2.3 启动实例

| 场景 | 命令示例 |
|---|---|
| 普通启动 | `vsenv start work` |
| AppContainer 隔离 | `vsenv start work --appcontainer --fake-hw` |
| Windows Sandbox | `vsenv start work --wsb` |
| 网络隔离 + 代理 | `vsenv start work --host --mac --proxy http://127.0.0.1:8080` |

### 2.4 常用命令

| 任务 | 命令 |
|---|---|
| 停止实例 | `vsenv stop work` |
| 删除实例 | `vsenv remove work` |
| 绑定 vscode:// 协议 | `vsenv regist work` |
| 解除绑定 | `vsenv logoff` |
| 手动修复协议 | `vsenv rest "C:\Program Files\Microsoft VS Code\Code.exe"` |

---

## 3. 进阶功能

- **硬件指纹伪造**  
  随机化 CPUID、磁盘序列号、MAC 地址，防止平台追踪。  
  使用 `--fake-hw` 开启，信息保存在注册表 `HKCU\Software\VSenv\<name>\Hardware`。

- **多语言界面**  
  添加 `--lang cn` 可切换中文提示。

- **守护模式**  
  防止其他程序篡改 `vscode://` 协议：  
  ```powershell
  vsenv regist-guard work   # 需管理员
  ```

- **脚本钩子**  
  实例停止时会自动调用 `vsenv-stop.ps1`，可在其中做自定义清理。

---

## 4. 目录结构

```
%USERPROFILE%\.vsenv\
└── <实例名>\
    ├── vscode\            # VS Code 离线包
    ├── data\              # 用户数据
    ├── extensions\        # 扩展
    └── *.wsb              # 动态生成的 Windows Sandbox 配置
```

---

## 5. FAQ

**Q1：启动时报 “Code.exe not found”？**  
A：请把离线包解压到 `实例\vscode\`，确保 `Code.exe` 位于该目录。

**Q2：AppContainer 启动失败？**  
A：需要 Windows 10 1709+；部分杀毒软件会拦截，请临时关闭或加白名单。

**Q3：如何更新 VS Code 版本？**  
A：直接替换 `实例\vscode\` 内的文件即可，用户数据与扩展不受影响。

---

## 6. 贡献 & 反馈

- 发现 Bug → 开 [Issue](https://github.com/dhjs0000/vsenv/issues)  
- 想加功能 → 提 [PR](https://github.com/dhjs0000/vsenv/pulls)  
- 讨论交流 → [Discussions](https://github.com/dhjs0000/vsenv/discussions)

---

## 7. 许可证

本项目以 [AGPL-3.0](./LICENSE) 开源。  
商业二次发行请遵守 AGPL 条款或联系作者获取商业授权。

---

> **May the Code be with you.**