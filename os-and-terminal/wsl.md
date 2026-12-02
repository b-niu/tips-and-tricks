# WSL2 技巧

Windows NTFS 与 WSL2 ext4 之间的路径互通。

## 路径互转

WSL 内置 `wslpath`，写自动化脚本时用来做格式化输出：

| 命令 | 结果 |
|------|------|
| `wslpath -u "D:\WorkSpace"` | `/mnt/d/WorkSpace` |
| `wslpath -w /etc/nginx` | `\\wsl.localhost\Ubuntu\etc\nginx` |

## 从 WSL 调起 Windows 程序

```bash
explorer.exe .   # 资源管理器打开当前 Linux 目录
code .           # 宿主机 VS Code 打开当前项目
```

## 资源管理器直达 Linux 目录

地址栏输入 `\\wsl.localhost`（旧写法 `\\wsl$`）回车，即可像访问 C 盘一样操作 Linux 文件。

建议把 `\\wsl.localhost\Ubuntu\home\<user>` 固定到左侧「快速访问」。

## 右键「在此处打开 WSL」

### 方案 A：接管 Windows Terminal（原生整合）

任意文件夹右键 → **在终端中打开** → 标签栏下拉 `˅` → **设置** → **启动** → 把 **默认配置文件** 从 PowerShell 改为 Ubuntu → 保存。

之后右键即启动 WSL 标签页，并自动 `cd` 到对应的 `/mnt/` 挂载路径。

### 方案 B：注册表动词

Win11 的 WSL 自带两个动词，命令都是 `wsl.exe --cd "%V"`：

| 位置 | 键 |
|------|-----|
| 文件夹空白处 | `HKLM\SOFTWARE\Classes\Directory\Background\shell\WSL` |
| 文件夹图标上 | `HKLM\SOFTWARE\Classes\Directory\shell\WSL` |

两者都带空的 `Extended` 值，所以默认只在 `Shift` + 右键时出现。

#### 为什么自己在 HKCU 建同名键无效

`HKCR` 是 HKCU 与 HKLM 的按值合并视图，同名键会被当成**同一个**动词：HKCU 只补上 `(default)` 标题和 `Icon`，`Extended` 仍从 HKLM 继承。合并是逐值叠加，HKCU 删不掉 HKLM 的值——这就是脚本里明明没写 `Extended`、条目却照样要按 Shift 的原因。

#### 免 Shift 显示：三条路选一条，别叠加

**只能选一条**。换名字和删 `Extended` 同时做，右键里会并排出现两条「在此处打开 WSL」——因为 `WSLHere` 和 `WSL` 是两个独立动词。

**最省事：用 ContextMenuManager 改**。右键该条目 → 其他属性 → 取消勾选「仅在按住 Shift 键后显示」。它改的就是 HKLM 里的 `Extended`，所以必须**以管理员运行**这个工具，否则改不动。同一菜单里另两个勾选对应 `NoWorkingDirectory`（不使用右键所处目录信息）等值，可以不管。

**A. 换个动词名（免管理员，可逆）**。新名字不参与合并，就没有 `Extended`：

```powershell
$basePath = "HKCU:\Software\Classes\Directory\Background\shell\WSLHere"
New-Item -Path $basePath -Force | Out-Null
Set-Item -Path $basePath -Value "在此处打开 WSL"
New-ItemProperty -Path $basePath -Name "Icon" -Value "wsl.exe" -PropertyType String -Force | Out-Null
New-Item -Path "$basePath\command" -Force | Out-Null
Set-Item -Path "$basePath\command" -Value 'wsl.exe --cd "%V"'
```

文件夹图标上也要的话，再建一份 `Directory\shell\WSLHere`；按 Shift 时会多出一条内置项，无害。

**B. 删掉内置的 `Extended`（需管理员）**。只剩一条，最干净：

```powershell
Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Classes\Directory\Background\shell\WSL' -Name Extended
Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Classes\Directory\shell\WSL' -Name Extended
```

要还原「藏在 Shift 后」，把空值加回去：

```powershell
New-ItemProperty -Path 'HKLM:\SOFTWARE\Classes\Directory\Background\shell\WSL' -Name Extended -Value '' -PropertyType String -Force
```

若之前跑过 HKCU 的注入脚本，顺手删掉同名重复项：

```powershell
Remove-Item -Path 'HKCU:\Software\Classes\Directory\Background\shell\WSL' -Recurse -Force
```

## 踩坑记录

- 内置 WSL 动词在 `HKLM` 里带 `Extended`，HKCU 同名键只做按值合并，压不掉它，于是「自己注入的菜单只在 Shift 后出现」。
- 换名字 + 删 `Extended` 同时做，会并排出现两条「在此处打开 WSL」。删掉自己建的 `WSLHere` 即刻恢复一条：

  ```powershell
  Remove-Item -Path 'HKCU:\Software\Classes\Directory\Background\shell\WSLHere' -Recurse -Force
  ```

- 内置项标题是 `@wsl.exe,-2` 本地化资源串，不要用中文标题硬覆盖，换语言就露馅。
- 右键文件夹**图标**走 `Directory\shell`，右键**空白处**走 `Directory\Background\shell`，两处要分别注册。
