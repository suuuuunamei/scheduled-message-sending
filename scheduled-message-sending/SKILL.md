---
name: scheduled-message-sending
description: 在指定时间通过微信给指定联系人发送一条消息。消息内容必须与用户原文逐字一致（不增删、不改写、不补充原文没有的信息），基于 Windows 微信桌面版 UI 自动化实现，发送前 OCR 校验内容，暂不支持发送图片。
whenToUse: 用户要求在未来的某个具体时间（如"今天 11:10 给 Sunamei 发『你好你好』"）通过微信发送消息、定时问候/提醒/通知时使用。
---

# 定时发送微信消息 (Scheduled Message Sending)

## 用途
在用户指定的时间点，通过**微信桌面版（Windows）**向指定联系人发送一条消息。消息内容必须与用户给出的原文**完全一致**——逐字传递，不得增删、改写，也不得编造原文里没有的信息。暂不支持发送图片/文件。

## 前置条件
- 微信桌面版已登录并运行（进程名 `Weixin`，主窗口标题「微信」）。
- 目标联系人存在于微信通讯录或最近会话中，可被搜索到。

## 必须遵守的三条硬性约束（本机环境已验证）

1. **中文内容用 Unicode 码点构造，禁止把中文字面量写进 `.ps1` 文件。**
   PowerShell 5.1 按 ANSI/GBK 读取无 BOM 的 `.ps1`，中文字面量会变成乱码，发出去就是乱码消息。
   - 在 pwsh **命令行**里用 `'你好你好'.ToCharArray() | ForEach-Object { '0x{0:X4}' -f [int]$_ }` 计算码点；
   - 再在脚本里用 `-join [char[]](0x4F60,0x597D,0x4F60,0x597D)` 还原。
   - 直接以 `pwsh -Command` 内联传入的中文是 UTF-8 安全的，只有落盘成 `.ps1` 才会乱码。

2. **不要用 Windows 计划任务（schtasks / Register-ScheduledTask）**——沙箱环境无 Task Scheduler 权限，会报「拒绝访问/找不到路径」。

3. **不要用 `Start-Process` 分离进程做定时等待**——沙箱会在父命令结束时杀掉全部子进程。必须用 **DSH 后台任务**（`run_in_background: true`）持有等待进程。

## 执行步骤

### 第 1 步：收集并锁定参数
从用户请求中提取三个要素，**消息逐字锁定**，不得改动：
- `时间`：目标时刻（今天/明天的 `HH:mm`）。
- `联系人`：微信里可搜索到的显示名（注意可能带后缀，如 `Sunamei.vrc`）。
- `消息`：原文（`$msg`）。

### 第 2 步：计算码点（仅当含中文）
```powershell
$msg.ToCharArray() | ForEach-Object { '0x{0:X4}' -f [int]$_ }   # 消息
$contact.ToCharArray() | ForEach-Object { '0x{0:X4}' -f [int]$_ } # 中文联系人名
```
ASCII 联系人名（如 `Sunamei`）直接写字符串即可。

### 第 3 步：确认目标时间未过
```powershell
Get-Date -Format "yyyy-MM-dd HH:mm:ss"
```

### 第 4 步：生成运行脚本（ASCII-only，临时文件，执行后即弃）
把下面两个文件写到临时目录（例如工作区 `_sched_send\` 下）。脚本内容只能含 ASCII，中文一律用第 2 步算出的码点。

**`runner.ps1`**（等待到点 → 调发送脚本）：
```powershell
param([int]$Hour=11,[int]$Minute=10,[int]$Second=0,[string]$Contact='',[string]$Message='')
$ErrorActionPreference='Stop'
$t = Get-Date -Hour $Hour -Minute $Minute -Second $Second
$n = Get-Date
if ($n -gt $t) { Write-Output 'target time passed'; exit 1 }
Start-Sleep -Milliseconds ([int](($t - $n).TotalMilliseconds))
& "$PSScriptRoot\send.ps1" -Contact $Contact -Message $Message
```

**`send.ps1`**（恢复微信 → 搜索 → 打开会话 → 粘贴 → OCR 校验 → 点发送 → 确认），骨架如下（含全部已验证的 UIA 细节）：
```powershell
param([string]$Contact='',[string]$Message='')
$ErrorActionPreference='Stop'
Add-Type -AssemblyName UIAutomationClient
Add-Type -AssemblyName UIAutomationTypes

# --- Win32: 鼠标点击 / 窗口恢复置前 ---
Add-Type -TypeDefinition @"
using System; using System.Runtime.InteropServices;
public class W {
  [DllImport("user32.dll")] public static extern bool SetCursorPos(int x,int y);
  [DllImport("user32.dll")] public static extern void mouse_event(uint f,uint dx,uint dy,uint d,UIntPtr e);
  [DllImport("user32.dll")] public static extern bool ShowWindow(IntPtr h,int c);
  [DllImport("user32.dll")] public static extern bool SetForegroundWindow(IntPtr h);
  [DllImport("user32.dll")] public static extern void keybd_event(byte v,byte s,uint f,UIntPtr e);
  public static void Click(int x,int y){ SetCursorPos(x,y); System.Threading.Thread.Sleep(120);
    mouse_event(0x2,0,0,0,UIntPtr.Zero); System.Threading.Thread.Sleep(80); mouse_event(0x4,0,0,0,UIntPtr.Zero); }
  public static void Front(IntPtr h){ keybd_event(0x12,0,0,UIntPtr.Zero); keybd_event(0x12,0,2,UIntPtr.Zero);
    ShowWindow(h,9); SetForegroundWindow(h); }
}
"@

$proc = Get-Process Weixin -ErrorAction SilentlyContinue | Where-Object { $_.MainWindowHandle -ne 0 } | Select-Object -First 1
if (-not $proc) { throw 'WeChat not running' }
[W]::Front($proc.MainWindowHandle); Start-Sleep -Milliseconds 1200
$root = [System.Windows.Automation.AutomationElement]::FromHandle($proc.MainWindowHandle)

function EditByClass($cls) {
  $c = New-Object System.Windows.Automation.PropertyCondition([System.Windows.Automation.AutomationElement]::ControlTypeProperty,[System.Windows.Automation.ControlType]::Edit)
  foreach ($e in $root.FindAll([System.Windows.Automation.TreeScope]::Descendants,$c)) { if ($e.Current.ClassName -eq $cls) { return $e } }
  return $null
}
function ClickRect($r) { [W]::Click([int]($r.X+$r.Width/2),[int]($r.Y+$r.Height/2)) }
function Keys($k) { (New-Object -ComObject WScript.Shell).SendKeys($k); Start-Sleep -Milliseconds 300 }

# 1) 搜索联系人（带校验重试）
$target = $null
for ($a=1; $a -le 3 -and -not $target; $a++) {
  $s = EditByClass 'mmui::XValidatorTextEdit'
  ClickRect $s.Current.BoundingRectangle; Start-Sleep -Milliseconds 700
  Keys '^a'; Keys '{DELETE}'; Set-Clipboard -Value $Contact; Keys '^v'; Start-Sleep -Seconds 2
  $c = New-Object System.Windows.Automation.PropertyCondition([System.Windows.Automation.AutomationElement]::ControlTypeProperty,[System.Windows.Automation.ControlType]::ListItem)
  foreach ($it in $root.FindAll([System.Windows.Automation.TreeScope]::Descendants,$c)) {
    $r = $it.Current.BoundingRectangle
    if ($r.X -gt 0 -and $r.X -lt 1020 -and $it.Current.Name -match [regex]::Escape($Contact)) { $target = $it; break }
  }
  if (-not $target) { continue }
  ClickRect $target.Current.BoundingRectangle; Start-Sleep -Seconds 2
  $tc = New-Object System.Windows.Automation.PropertyCondition([System.Windows.Automation.AutomationElement]::ControlTypeProperty,[System.Windows.Automation.ControlType]::Text)
  $ok = $false
  foreach ($t in $root.FindAll([System.Windows.Automation.TreeScope]::Descendants,$tc)) {
    if ($t.Current.AutomationId -match 'current_chat_name_label' -and $t.Current.Name -match [regex]::Escape($Contact)) { $ok = $true }
  }
  if (-not $ok) { $target = $null }
}

# 2) 粘贴消息（码点构造的中文，剪贴板为 UTF-16，不会乱码）
$inp = EditByClass 'mmui::ChatInputField'
ClickRect $inp.Current.BoundingRectangle; Start-Sleep -Milliseconds 600
Set-Clipboard -Value $Message; Keys '^v'; Start-Sleep -Seconds 1

# 3) 发送前 OCR 校验（内容必须与原文一致，否则不发送）
#    截取输入框区域，用 Windows OCR 识别，去空白后与 $Message 精确比对。
#    （OCR 代码见下节「OCR 校验」，此处为校验点。）

# 4) 点击发送按钮（class=mmui::XOutlineButton）
$bc = New-Object System.Windows.Automation.PropertyCondition([System.Windows.Automation.AutomationElement]::ControlTypeProperty,[System.Windows.Automation.ControlType]::Button)
$btn = $null
foreach ($b in $root.FindAll([System.Windows.Automation.TreeScope]::Descendants,$bc)) { if ($b.Current.ClassName -eq 'mmui::XOutlineButton') { $btn = $b } }
ClickRect $btn.Current.BoundingRectangle; Start-Sleep -Seconds 3
```

> 说明：以上代码是**参考实现**，供 Agent 在执行时按需落地；技能目录本身不打包脚本文件，避免冗余。

### 第 5 步：启动后台定时任务
用 **DSH 后台任务**（`run_in_background: true`）运行 `runner.ps1`：
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File "<临时目录>\runner.ps1" -Hour 11 -Minute 10 -Second 0 -Contact "<联系人>" -Message (-join [char[]](<码点>))
```
任务到点会自动恢复微信窗口 → 搜索并打开会话 → 粘贴消息 → 校验 → 发送 → 最小化还原。

### 第 6 步：核对结果
后台任务完成后，检查发送脚本输出：
- 出现 `SEND CONFIRMED` 或聊天区 OCR 读到原文 = 成功。
- 出现 `ERROR:` = 按错误信息排查后重试。

## 发送前内容校验（防乱码误发，实测后的两级方案）

微信 4.0 的 UIA 读回中文**不稳定**：同一内容有时返回正确文本、有时返回乱码（UTF-8 字节被按 GBK 解码、去除私有区字符）。因此校验必须同时容忍这两种形态，并按以下顺序判定：

**第一级：UIA 读回值匹配（首选，不依赖屏幕）**
- 读取输入框 `ValuePattern.Value`，与以下任一形态**完全相等**即通过：
  - 消息原文 `$Message`；
  - 原文的乱码变体：`[Encoding]::GetEncoding(936).GetString([Encoding]::UTF8.GetBytes($Message))` 再去掉 `U+E000–U+F8FF` 私有区字符。
- 该级不依赖屏幕渲染，窗口被其他应用遮挡时依然可靠。

**第二级：OCR 兜底（仅当第一级不通过时）**
- 先调用 `SetProcessDPIAware()` 再截图（**必须**：否则进程按 150% DPI 虚拟化只看到 2/3 尺寸画面，物理坐标裁剪会越界导致识别为空）。
- 裁剪输入框**顶部文本行**并放大 3 倍，用 Windows OCR（zh-CN）识别；空结果重试一次。
- 判定：识别文本去空白后，**包含**原文（精确子串），或与原文**编辑距离 ≤ max(1, ⌊len×15%⌋)**（容忍 OCR 对相似字形如「货/叱」的单字误识别，但整段乱码编辑距离很大仍会被拦截）。

两级都不通过才中止并记录 `ERROR: pre-send content check failed`，不发送。

## 输入 / 输出约定
- **输入**：`时间`、`联系人`、`消息原文`（逐字）。
- **输出**：
  - 成功：发送后在聊天记录中可见该消息，日志含 `SEND CONFIRMED`。
  - 失败：日志含 `ERROR:` 行，微信里无任何消息发出（不会发出空消息或乱码）。
- **消息保真**：发出的内容 = 用户原文；本技能不会生成、改写或补充任何原文没有的文字。

## 已知限制
- 暂不支持发送图片、文件、语音、表情。
- 需要微信桌面版在线且未锁屏（UI 自动化依赖交互式桌面会话）。
- 依赖 Windows 自带 OCR 引擎（`zh-CN` 语言包缺失时会回退到系统语言，可能影响中文校验精度）。

## 健壮性要点（本机实测补充）

以下几条是在真实微信 4.0 + Windows 环境实测后补充的，Agent 落地脚本时必须遵守：

1. **打字前先确保前台并聚焦控件**：`SendKeys` 只把按键发往**前台窗口的焦点控件**；而鼠标点击一个非前台窗口时，第一次点击通常只"激活窗口"、不会聚焦到目标控件。所以每次发送按键前都要：先 `SetForegroundWindow`（失败用 Alt 键技巧 + `ShowWindow(SW_RESTORE)` 重试）确认前台，再对目标控件调用 UIA `SetFocus()`，最后才 `SendKeys`。
2. **搜索框可能不存在**：用户可能把微信停在「发现 / 通讯录 / 收藏」等标签页，此时聊天搜索框（`mmui::XValidatorTextEdit`）不在 UIA 树里。若找不到搜索框，先点击左侧第一个标签按钮（`mmui::XTabBarItem`，即「微信」）切回聊天视图，再找一次。
3. **调用脚本必须带 `-WindowStyle Hidden`**：否则会弹出 PowerShell 控制台窗口抢走前台，并遮挡 OCR 截图区域，导致粘贴失效、OCR 读到命令行文本。
4. **OCR 用放大 + 聚焦文本行**：把输入框**顶部文本行**裁剪出来并放大 3 倍再识别，能显著提高中文识别率；直接识别整个输入框可能漏掉中文字符（只识别出数字/英文部分）。
5. **搜索用校验重试**：粘贴联系人名后，先校验搜索框值非空、再确认点击结果后聊天标题匹配，失败重试（见上方 `send.ps1` 骨架的 for 循环）。

## 常见问题排查
| 现象 | 原因与处理 |
|---|---|
| 消息变成乱码 | `.ps1` 里写了中文字面量 → 改用 Unicode 码点构造 |
| 点击无效 / 打开了错误的会话 | 微信窗口最小化或被遮挡 → 脚本会自动 `ShowWindow(SW_RESTORE)` 置前；仍失败检查微信是否运行 |
| 找不到联系人 | 搜索词与通讯录显示名不一致（可能带后缀）；中文联系人名务必用码点构造后传入 |
| 找不到搜索框 | 微信停在「发现/通讯录/收藏」等页 → 先点左侧「微信」标签切回聊天视图 |
| 按键没反应 / 粘贴失败 | 微信未前置，或弹出控制台窗口抢焦点 → 确保前台 + `SetFocus` + 脚本用 `-WindowStyle Hidden` |
| OCR 只识别出部分文字 | 裁剪整个输入框识别率低 → 裁剪顶部文本行并放大 3 倍 |
| OCR 校验拦截（不发送） | 输入框渲染内容与原文不一致；查看日志中 OCR 识别结果，确认后重试 |
| 到点未发送 | 目标时间已过（脚本会记录 `target time passed` 并退出）；或后台任务被中断，需重新下发 |
| 锁屏/远程桌面 | 输入注入可能失败，日志会记录 `ERROR`，需在解锁状态下重试 |
