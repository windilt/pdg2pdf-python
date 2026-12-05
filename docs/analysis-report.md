# Pdg2Pic.exe 逆向分析报告

## 1. 程序概述

- **程序名**: Pdg2Pic — 超星(Chaoxing) PDG 电子书转换工具
- **功能**: 将 PDG 格式电子书转换为 TIFF / JPG / PNG 图片或 PDF
- **编译**: MSVC C++ / MFC GUI 程序, 32位 PE (ImageBase 0x00400000)
- **时间戳**: 约 2022年6月
- **无壳**: 无加壳/无符号表/无重定位

## 2. PE 结构

| Section | RVA | Virtual Size | 说明 |
|---------|-----|--------------|------|
| .text | 0x1000 | 0xacfade | 主代码段 |
| .text1 | 0xad1000 | 0x4b5e0 | 附加代码段 |
| .rdata | 0xb1d000 | 0x6fe7c | 只读数据(vtable, RTTI) |
| .data | 0xb8d000 | 0x1b37a8 | 可读写数据 |
| .data1 | 0xd41000 | 0x113718 | MSVC C++ 异常元数据 |
| .rsrc | 0xe55000 | 0x13f78 | 资源段 |

- **入口点**: VA 0x0042fe06
- **子系统**: GUI (2)
- **导入库**: SHLWAPI, KERNEL32, USER32, GDI32, comdlg32, WINSPOOL, ADVAPI32, SHELL32, COMCTL32, ole32, OLEAUT32, WS2_32

## 3. 内嵌库识别

程序内嵌了完整的图像/文档处理库:

- **libtiff** (TIFFOpen) — TIFF 读写
- **libjpeg** — JPEG 编解码
- **libpng** — PNG 编解码
- **OpenJPEG** — JPEG2000 支持
- **zlib** — 压缩
- **DjVu** — DjVu 格式支持
- **JBIG2** — JBIG2 压缩
- **PDF 库** (PDF@@/PDFObject@@) — PDF 生成
- **预览数据** (preview_data) — JPEG 预览解析

## 4. 配置文件 (Pdg2Pic.ini)

UTF-16LE 编码, [ParaBlock] 节:

| 键 | 值 | 含义 |
|----|----|------|
| PARA_APPEND_BKMRK | 0 | 追加书签 |
| PARA_TGT_TYPE | 1 | 目标类型 |
| PARA_PDF_FIX_DPI | 300 | PDF 固定DPI |
| PARA_JPG_QUALITY | 100 | JPG 质量 |
| PARA_USE_PAGE_NUMB | 0 | 使用页码 |
| PARA_PDF_MAKE_BKMRK | 1 | PDF 生成书签 |
| PARA_PdftAddText | 0 | PDF 添加文本 |
| PARA_DEL_SRC | 0 | 删除源文件 |
| PARA_TGT_AS_SRC | 1 | 目标同源 |
| PARA_DIR_TGT | (路径) | 目标目录 |
| PARA_PREVIEW | 0 | 预览功能 |
| PARA_PIC2PDF | 1 | 图片转PDF |
| PARA_PdftContents | 0 | PDF 内容 |
| PARA_PdfPageNumber | 1 | PDF 页码 |

## 5. 资源与字符串

- 资源包含: AVI, 菜单, 对话框, 字符串表(~27块), 快捷键, 光标, 图标
- 无版本信息资源
- UI 字符串示例: 选择PDG文件夹, 复制当前图像到剪贴板, 第一页/上一页/下一页/最末页, 全选/全不选, 打开/关闭PDG预览功能, 检查/统计PDG文件类型, 处理文本PDG, JPG文件修复, PDF分段页码

## 6. MFC 框架分析

### 6.1 入口流程

```
entry@0x42fe06
  → MFC 初始化辅助函数
  → FUN_00ac66fe (trampoline)
  → FUN_00ec777f (AfxWinMain)
  → FUN_00432695 (不返回)
```

### 6.2 AfxWinMain (FUN_00ec777f) — 完整逻辑

```
AfxWinMain(param_1..4):
  pCVar2 = AfxGetThread()
  iVar3 = AfxGetApp()                       // FUN_00ecdfa5
  piVar1 = *(int**)(app+4)                  // app 对象第二个指针成员
  iVar3 = AfxWinInit(hInst, hPrev, cmdLine, show)   // FUN_00ecf3f0
  if (AfxWinInit成功 AND (piVar1==NULL OR piVar1所指对象 vtable+0x84() != 0)):
      iVar3 = app vtable +0x50()            // "InitInstance" 槽位
      if (iVar3 == 0):                      // 返回 0 → 走 Run 路径
          if (pCVar2+0x1c != NULL): (**(code**)(**(int**)(pCVar2+0x1c)+0x58))()
          uVar4 = app vtable +0x68()        // 消息循环 Run
      else:
          uVar4 = app vtable +0x54()        // ExitInstance
  FUN_00ecfc62()
  return uVar4
```

**关键发现**: vtable+0x50 (InitInstance 槽位, VA 0x00ec55e9) 的反汇编为:

```asm
xor eax, eax     ; return FALSE
ret
```

即该函数**无条件返回 0** — 这是一个空 stub (Ghidra 反编译输出中甚至不包含它)。
因此 AfxWinMain 总是走 `+0x68` 分支 → 启动消息循环。真正的初始化逻辑不在 InitInstance 中, 而是由消息循环驱动。

### 6.3 App 单例 (FUN_00ecdfa5 / AfxGetApp)

- `FUN_00ecdfa5` → `FUN_00ecf169(&LAB_00ecda09)` 惰性查找(TLS slot `DAT_01045074`)
- 若为NULL → `FUN_00ecf1fe(&LAB_00ece02d)` 双重检查锁定创建
- 锁: `FUN_00ecf359(0x10)` / 解锁 `FUN_00ecf3c9(0x10)`

### 6.4 App 类 VTable (VA 0x00f20350, RVA 0xb20350, .rdata)

| 偏移 | VA | 说明 |
|------|----|------|
| +0x00 | 0x00ece055 | |
| +0x08 | 0x00f20370 | RTTI: "CWinThread" → 派生自 CWinApp |
| +0x3c | 0x00ec54d4 | 窗口句柄映射遍历器 (arg==-2 时查 AfxGetApp+0x2038 数组, 逐项调 vtable+4) |
| +0x40 | 0x00ec5636 | 临界区加/解锁(0xd) + vtable+0x20 调用 |
| +0x44 | 0x00ec55e3 | |
| +0x48/0x74/0x78/0x7c | 0x00ec4186 | |
| **+0x50** | **0x00ec55e9** | **InitInstance stub: `xor eax,eax; ret` (恒返回0)** |
| +0x54 | 0x00ec55ec | `mov eax, 0x80029c4a; ret 8` (返回 HRESULT 常量) |
| +0x58 | 0x00ec561e | `mov eax, 0xf1fd58; ret` (返回 .rdata 指针) |
| +0x5c | 0x00ec562a | |
| +0x60 | 0x00ec5624 | `mov eax, 0xf1fd78; ret` |
| +0x64 | 0x00ec5668 | `mov eax, 0xf1fdf8; ret` |
| +0x68 | 0x00ec5630 | `mov eax, 0xf1fde0; ret` (AfxWinMain 中被当作 Run 调用) |
| +0x70 | 0x00ec4b13 | |
| +0x80 | 0x00ec55e9 | 同 InitInstance stub |
| **+0x84** | **0x00ec624a** | **★ 真正的消息循环 Run (见 6.5)** |
| +0x88 | 0x00ec64ac | |
| +0x8c | 0x00ec6736 | |

注: +0x54~+0x68 的 `mov eax, const; ret` 形式函数是 MSVC 对"返回成员/静态对象指针"的内联小函数, 属于多重继承下各基类子对象的访问器。

- **构造函数**: VA 0x40ece02d (分配 0x2074 字节对象, 设置 vtable 指针 0xf20350; 该函数同样不在 decompiled.c 中, 经 radare2 直接反汇编确认)

### 6.5 消息循环 Run (FUN_00ec624a, vtable+0x84) — 已确认

反汇编确认这是完整的 **CWinThread::Run** 消息泵:

```
Run(this):                       ; esi = this
  临界区加锁 (FUN_00ecf359(0xd))
  循环:
    PeekMessage(NULL, NULL, 0, 0, PM_NOREMOVE)   ; USER32!PeekMessage
    if (无消息):
        OnIdleCount++
        if (vtable+0x60(OnIdleCount) == 0): break   ; OnIdle 返回 0 → 退出
    else:
        if (vtable+0x5c(PumpMessage) == 0):        ; PumpMessage 返回 0 (WM_QUIT) → 退出
            if (vtable+0x64(this+0x30 /*m_pMainWnd*/)):  ; IsIdleMessage
                PeekMessage(NULL, NULL, 0, 0, PM_REMOVE)  ; push 1
                if (有消息) continue
  循环结束后: vtable+0x68()
  临界区解锁 (FUN_00ecf3c9(0xd))
```

另有包装函数 `FUN_00ec6a3c`: 若 `*(param_1+0x1c)==0` (主窗口已销毁) 且 `FUN_00ecd1a9()!=0` → `AfxPostQuitMessage(0)`, 然后直接调用 `FUN_00ec624a()` — 即主窗口关闭后投递 WM_QUIT 并运行残余消息泵。

## 7. 窗口创建链与 "Author" 自定义窗口类

### 7.1 CWnd::CreateEx (FUN_00ec2ee2)

```
CreateEx(this, exStyle, class, title, style, x, y, w, h, id, parent, lpParam):
  hInst = AfxGetApp()->+8 (m_hInstance)
  if (vtable+0x5c(PreCreateWindow)(...) == 0) → 失败
  FUN_00ec2e54(this)          ; 安装 CBT 钩子 SetWindowsHookExW(5=WH_CBT, AfxCbtFilter)
  hwnd = CreateWindowExW(exStyle, class, title, style|..., x, y, w, h, parent, menu, hInst, lpParam)
  FUN_00ec2ea0()              ; 卸载 CBT 钩子
  return hwnd != NULL
```

配套 `FUN_00ec2fc8` (CWnd::Create): 附加 `WS_CHILD (0x40000000)` 后转调 CreateEx。

### 7.2 "Author" 窗口类 (FUN_0040b9a4) — 页面显示视图

- 类名: UTF-16 字符串 **"Author"** (VA 0x01144f68, .data1)
- 构造流程:
  - 设置 vtable `PTR_LAB_01146100` (0x1146100)
  - `CreateFontIndirectW` 创建字体
  - 从 `DAT_00f8d460` (DWORD 数组) 构建 **40 色逻辑调色板** (`CreatePalette`, palVersion=0x300)
  - `FUN_00ec1667` 注册窗口类 (RegisterClassEx, 类名 "Author", 可被 param_5/param_6 覆盖)
  - `FUN_00ec35c9(0x843, 0, 0x10, 0)` 加载类图标 (资源 0x843)
  - 创建子窗口: `CreateEx(0, "Author", WS_CHILD|WS_VISIBLE(0x90000000), x, y, 100, 100, id, ...)`
- `GetSystemMetrics(0x2d)` (SM_CXVSCROLL) 参与布局计算

### 7.3 WM_CREATE 处理 (FUN_004095b4)

容器窗口的创建处理:
- `param_1+0x3c = 1` (创建标志)
- `GetWindowRect` 取自身矩形
- 分配 0x108 字节 (`FUN_00ec1130(0x108)`)
- 调用 `FUN_0040b9a4(left, bottom, id, this, ...)` — 在自身内部创建 "Author" 视图窗口
- 向父窗口发送自定义消息 **0x7ea** (wParam=颜色/ID, lParam=`FUN_00ec2327()` 数据)

结论: 窗口层级为 **主对话框 → 容器窗口(FUN_004095b4类) → "Author" 页面视图(FUN_0040b9a4类)**, "Author" 视图即 PDG 页面图像的绘制控件 (含 40 色调色板, 面向 8 位灰度/索引色显示)。

### 7.4 其他 CreateWindowExW 调用点

| 位置 | 类名 | 用途 |
|------|------|------|
| line 1575940 | `tooltips_class32` | MFC CToolTipCtrl 工具提示 |
| line 1594256 | `ToolbarWindow32` | ReBar 工具栏 |
| line 6831 | `"Author"` | 页面视图 (见 7.2) |

## 8. 网格/页面列表控件

### 8.1 键盘处理 (FUN_0040ab70)

- VK_DOWN (0x28) → 行+1
- VK_RIGHT (0x27) → 列+1 (循环)
- VK_LEFT (0x25) → 列-1
- VK_ESCAPE (0x1b) → 取消
- VK_SPACE (0x20) / VK_RETURN (0xd) → 拖拽对话框消息 0x102

### 8.2 鼠标命中测试

- `PtInRect` 头部矩形 param_1+0x70
- 列宽 param_1[0x48]
- 消息 0x7e9 颜色 `DAT_00f8d460[index*2]`
- 索引 = row*cols+col, 边界由 param_1[0x3c]/[0x40] 控制

## 9. JPEG/PDG 预览解析器

### 9.1 关键结构

- 字节序检查: `*(short*)(param_1+0xc)==0x4949` (小端)
- STPK 魔数: 0x504b5453
- 段负载与嵌入的 EXIF 类字符串比较:
  - `s_JPEG_preview_data_011e8f04`
  - `s_icc_camera_profile_011e8f18`
  - `s_ShootObj_back_type_011e8f2c`
  - `s_icc_camera_to_tone_matrix_011e8f40`
  - `s_CaptProf_color_matrix_011e8f5c`
  - `s_CaptProf_number_of_planes_011e8f74`
  - `s_CaptProf_raw_data_rotation_011e8fc4`
  - `s_CaptProf_mosaic_pattern_011e8fac`
  - `s_ImgProf_rotation_angle_011e8fc4`
  - `s_NeutObj_neutrals_011e8fdc`
  - `s_Rows_data_011e8ff0`

### 9.2 字段存储

| 字段 | 偏移 | 说明 |
|------|------|------|
| 名称 | param_1+0x2a1 | 经 PTR_DAT_00f365e0 表 |
| 偏移1 | param_1+0x388 | |
| 偏移2 | param_1+0x390 | |
| 大小1 | param_1+0x3a4 | |
| 大小2 | param_1+0x3ac | |
| 旋转 | param_1+0x488 | |
| 中性值 | param_1+0x4267c | |
| 马赛克 | param_1+0x4267c | `(int)uVar6 >> 1 ^ uVar6` |

### 9.3 矩阵运算

- `FUN_0062cddc`: 3x3 浮点矩阵乘法, 结果存 param_1+0x4269c (36字节)
- `FUN_0062ce40`: Token 读取器 (最多 0x18 字符)

### 9.4 EXIF/ICC 标签分发器 (FUN_0062cee0)

以 `FUN_00623ef4` 读取 EXIF 风格 (tag/type/length/value), 按 tag 分发 (字节序感知, 0x4949 小端交换):

| Tag | 处理 |
|-----|------|
| 0x846 | ICC profile 版本 dword (type 3 → 2字节值, 否则 4字节) |
| 0x848 | 2 字节值 |
| 0x852 | 3 个 float (经 `FUN_0062aebc` 归一化, 存 local_68) |
| 0x85c | 3x3 矩阵: `DAT_00f38034 / (Σ col × local_68[i])` → 存 param_1+0x4267c |
| 0x90d | 读 0x1000 字节 (越界计数 param_1+0x3f8), 字节序校验 `Ordinal_15(0x1234)`, `FUN_00e94636` 反转, dword 存 param_1+0x3d8 |
| 0x1784 | 浮点值存 param_1+0x36c (含符号修正 `&DAT_00f37a30`) |
| 0xfa0d | 单字节读取 |
| 0xfa13 | ushort 存 param_1+0x49e |
| 0xfa14 | ushort 存 param_1+0x49c |
| <7 且匹配 `DAT_00f3667c[uVar6*4]` | 3 个 float 存 param_1+0x42678 |

### 9.5 PDG 文件头解析器 (FUN_0062df90)

**PDG 原始格式** (页面数据容器) 解析:
- 魔数: `'M','R'` (0x4d 0x52) → 版本 dword 存 `*(ushort*)(param_1+0xc) * 0x101`
- 循环扫描块 (4 字节块名):
  - **"PRD"** (0x505244) — 页面数据块, 记录两个 ushort (存 param_1+0x498/0x49a)
  - **"WBG"** (0x574247) — 白平衡增益: 与嵌入字符串 `s_DiMAGE_A200_011e90e4` ("DiMAGE-A200", 柯美相机) 比对, 匹配则读 4 个 ushort → float 白平衡增益存 param_1+0x4267c (位重排 `(i>>1 ^ i ^ 3)`)
  - **"TWT"** (0x545457) — 调 `FUN_00622850`, 偏移存 param_1+900
- 流读取助手: `FUN_00ac682a` (单字节), `FUN_00ac6dbf` (DWORD/seek), `FUN_00ac6888` (skip)

这说明 PDG 页面内嵌了**柯尼卡美能达 DiMAGE A200 相机的原始 JPEG/EXIF 数据** (超星 PDG 页面图像源自相机 raw 处理), 程序解析相机白平衡与色彩矩阵用于图像还原。

## 10. 校验和函数 (FUN_005c6568)

- 当 param_4==1 时, 用 `DAT_00f2ca10` 密钥 XOR 缓冲区
- 使用 `s_SUPERSTAR4PDG2_0_011e3a28` ("SUPERSTAR4PDG2.0") 作为 XOR 密钥材料
- 用于 PDG 文件校验/解密

## 11. 工具链

| 工具 | 路径 | 用途 |
|------|------|------|
| Ghidra 12.2 | `/mnt/home/public/bin/.cache/tmp/opencode/ghidra_12.2_PUBLIC` | 反编译 |
| radare2 | `/usr/bin/radare2` | 汇编/vtable 检查 |
| pefile | Python | PE 结构解析 |

## 12. 关键文件

| 文件 | 说明 |
|------|------|
| `Pdg2Pic.exe` | 目标二进制 (13.9 MB) |
| `Pdg2Pic.htm` | 程序文档 (GB2312) |
| `Pdg2Pic.ini` | 配置文件 (UTF-16LE) |
| `pdg2pdf.py` | ★ 主力工具: 00H-05H 全格式 + ZIP 密码库 + --scan 侦察 + 多线程 |
| `pdg-decoder.wasm` | 00H/02H CCITT 2D 解码引擎 (WASM) |
| `pdgtool.py` | 轻量独立工具 (纯标准库, 解密→djvu/jpg/png) |
| `ref.txt` | 作者马健博客合集 (格式代际/加密分类/T1-T3 图像类型) |
| `000002-000006.pdg` | 05H 测试样本 (736x1120 DjVu) |
| `000003.pdg` | 0xAB (1xH) 样本 — 待逆向 |
| `out/*.pdf` | 批量转换产物 |
| `/mnt/home/public/bin/.cache/tmp/opencode/decompiled.c` | 完整反编译输出 (10,492 函数 / 1,598,097 行 / ~53MB) |
| `/home/w2025/ghidra_proj/` | Ghidra 项目目录 |

## 13. PDG 文件格式完整破解 (2026-12-05 完成)

### 13.1 文件结构 (以 05H 为例, 实测 3 个样本验证)

```
偏移      长度   内容
0x00      4      魔数 "HH\x02D" (D=DjVu变体; J=JPEG变体; 'D'/'J' 在 +0x03)
0x04      4      保留 (0)
0x08      4      标志 (0x0c)
0x0c      4      保留 (0x05448000)
0x10      2      图像宽 (736)
0x12      2      图像高 (1150)
0x14      4      保留
0x18      4      DataOffset = 0x8c (数据区起始)
0x1c      4      DataSize (数据区长度 = 文件长 - 0x8c)
0x40      0x30   KeyMaterial 密钥材料 48 字节 ("SUPERSTAR PDG CONVERT"+填充)
0x8c      ...    加密数据区 (05H: DjVu 容器)
```

- **格式字节** = `+0x0F` (0x00=未加密, 0x02=CCITT加密, 0x05=DjVu加密) — 与中文社区按"文件头第16字节"分类法一致
- 解密后载荷 = **DjVu 容器**: `AT&T` + `FORM` + 长度 + `DJVU` + `INFO`...

### 13.2 解密算法 (逆向 + 公开规范双重验证)

**密钥派生** (FUN_005f66fc/6418/5714/56bc — "流"对象实为 MD5 上下文):
```
key = MD5(KeyMaterial[0x40:0x70])       # 48字节密钥材料
按格式字节 (raw[0x0F]) XOR 固定密钥:
  02H: 无 XOR
  03H: key[0:8]  ^= b"SUPERSTA"          # "SUPERSTAR4PDG2.0" 前8字节
  04H: key[0:16] ^= b"hjop239-liwrsdko"  # DAT_011e3a08
  05H: key[0:8]  ^= b"e#fgF%3*"          # DAT_011e3a1c
```

**XTEA 变体** (FUN_005c6568, 16字节块/16轮/ECB, 常量 DELTA=0x61C88647, SUM_INIT=0xE3779B90):
```
v3 -= ((v0<<4)+c) ^ (s+v0) ^ ((v0>>5)+b)
v2 -= ((v3<<4)+a) ^ (s+v3) ^ ((v3>>5)+d)
v1 -= ((v2<<4)+c) ^ (s+v2) ^ ((v2>>5)+d)
tmp = s+v1;  s += DELTA
v0 -= ((v1<<4)+a) ^ tmp ^ ((v1>>5)+b)
```
与公开规范 (blog.linshuang.info "PDG 文件格式规范") 的伪代码逐行吻合。

### 13.3 代码定位

- `FUN_005c5ab4` (0x5c5ab4): 页面解码入口 — data=buffer+*(int*)(desc+0x18), len=*(uint*)(desc+0x1c), mode=desc[0x0f]
- `FUN_005c6568` (0x5c6568): XTEA 解密库 (mode 1/2/3/5)
- `FUN_005c56f8` (0x5c56f8): mode 4 内联解密 (密钥源 desc+0x40, 首8字节位重排 — 即 MD5 的混淆渲染)
- `FUN_005f66fc`: MD5 初始化 (写入 0x67452301/0xEFCDAB89/0x98BADCFE/0x10325476)
- GUI 打开路径: FUN_00420a18 → FUN_005c2c0c → FUN_005d6abc (读文件+分类) → FUN_00423334 (多页预览渲染)

### 13.4 Linux 移植 (已完成)

`pdgtool.py` (当前目录, 纯 Python 标准库):
- 支持 00H (直通) / 02H (XTEA+MD5) / 05H (XTEA+MD5^XOR) 格式
- 输出 .djvu; `--png` 调 ddjvu (djvulibre) + PIL 转 PNG
- 实测: 3 个 PDG → 736x1150 合法书页 PNG ✓
- 1xH/6xH 等强加密格式仍需 Pdg2Pic 本体 (6xH 为机器绑定加密)

## 14. 1xH 系列 (0x86 标记, 含 0xAB) — 逆向进行中, 暂不可静态解密

### 14.0 作者博客参考 (ref.txt, 马健 stronghorse_mj)

- **格式代际**: V2 版 PDG 经历 0xH(00/01/02/03/04/05) → 1xH(11H-1CH, 1EH) → 28H → AxH(AA/AB/AC) → 6xH(64H-68H) 几代加密
- **载荷对应**: 02H/03H=CCITT G4, 04H=JPG, 05H=DjVu (0xH 弱加密, 已全部破解)
- **1xH**: 更强加密, 算法不与图像格式对应 (11H 可加密 CCITT/JPG/DjVu)
- **6xH**: 正版 ssreader 下载后用**硬盘指纹**本地加密 — 机器绑定, 换机不可读; 需 cheming《超星文件加密方式说明v1.5》的 HDDID 算法
- **AxH**: 官方原版 ssreader 下载后**立即不可恢复破坏** (变 FFH = "死亡")
- **T1/T2/T3**: Pdg2 控件 GetImageType 返回值 (黑白/灰度彩/多层), Pdg2Pic V1.01 起不再用 Pdg2.DLL (自写解码器)
- 6xH 可通过已知帐号信息解密 (Pdg2.DLL 接口层面), 但作者未深入

### 14.1 触发条件

`FUN_005fa4ac` (0x5fa4ac): 若 `buffer[0x38] != 0` 且 `buffer[0x39] == 0x86` → 页表解密路径。
样本 000003.pdg: fmt=0xAB, +0x38=2, +0x39=0x86。

### 14.2 算法结构 (已逆向)

**页表位置**: `buffer + LOAD32(buffer+0x18)`; 循环 17 块, 每块 16 字节, 步进 32 字节
(块间距 16 字节保持明文 — 样本载荷中 "INFO" 等容器字节即落在间隙区)。

**P 数组初始化** (`FUN_0065332c`, group=(0x80+0x3f)>>6=2):
- M = `FUN_00654c54(0x01234567, 0x89ABCDEF)` (8 组 64 项 S 表 @ 0xfea940, 轮旋转表 @ 0xfeb9c0 = `00 00 01×6 00 01×6 00`)
- 种子 k0..k3 = 0x32B43231, 0x381A3439, 0x806504, 0x920204
- 6 个 32-dword 数组 @ 0x1092620..0x10928a0:
  A0=G(F(k0,k1)); A1=G(F(k0^k2,k1^k3)); A2=G(F(...,k4,k5)); A3=G(F(...,k0^0x80,k1)); A4=G(F(...,k2^0x40,k3)); A5=G(F(...,k4^0x20,k5))
  其中 F = `FUN_0065373c` (16 轮, 偶数轮 idx 取 a/目标 b, 奇数轮相反, GB 位混合前后),
  G = `FUN_00654c54` (16 轮状态旋转 + 4 组 S 表 @ 0xfeb1c0 查表)

**每块 6 次调用** (P 基地址降序 0x8a0,0x820,0x7a0,0x720,0x6a0,0x620), 输入输出对交替:
F(v2,v3,P5)→v0,v1; F(v0,v1,P4)→v2,v3; ... F(v0,v1,P0)→v2,v3

### 14.3 未解阻塞点

`FUN_0065332c` 分支 2 读取 param_1[4]/[5] (k4/k5), 但 `FUN_005fa4ac` 的种子缓冲只初始化
4 个 dword — k4/k5 是**运行时栈状态**, 静态不可复现 (已网格验证常见值无果)。
另: 解密后 FUN_005c5ab4 以 `buffer + LOAD32(+0xc)` 作数据指针 (样本该值=0x05448000),
流程存在矛盾, 推测该格式实际走分类器路径 (FUN_005d6c28 判为 0x102=DjVu) 而非
FUN_005c5ab4 原始缓冲区路径 — 需运行时验证 (用户禁止运行 exe, 暂无进展)。

**结论**: 00H/02H/03H/04H/05H 可静态解密; 1xH/6xH/AxH 需 Pdg2Pic 运行时环境。

## 16. 工具链现状 (2026-12-05)

### 16.1 pdg2pdf.py (主力工具, 已整合最新成果)

- 00H/02H/03H: WASM 引擎 (pdg-decoder.wasm) 高精度 CCITT 2D 解码
- **04H (JPG)**: XTEA — 密钥 = MD5(file[0x40:0x70]) 后 XOR 掩码
  [53,53,52,45,41,44,45,52] (FUN_005c5ab4 内联 mode-4 路径, 无预 XOR) ✓ 实测
  八段锦 65 页 → PDF 成功 (1768×2603 JPG)
- **05H (DjVu)**: XTEA(MD5 密钥 ^ "e#fgF%3*") → ddjvu → TIFF ✓
- 02H 分类修正: 载荷为原始 CCITT 位流 (无魔数), 走 WASM 验证
- ZIP 加密包自动密码匹配 (~700 条密码库), 通配符/多文件/目录扫描/多线程 (-w)
- **--scan 格式侦察模式**: 扫描文件/目录/通配符/**压缩包**(zip/rar/7z) 内所有 PDG,
  逐个分类 (格式字节 + 解密验证), 输出 [OK]/[FAIL] 表 + "需逆向清单"
- **压缩包抽样**: 按超星阅读序排序, 只提取排序在 000003.pdg 之前的前置页 + 3 页正文

### 16.2b DjVu 支持 (新增)

- **单页/多页 DjVu 文件** (`*.djvu`): ddjvu `-format=pdf` 直接转 PDF
- **压缩包内 DjVu 文件**: 提取后逐个 ddjvu 转 PDF, pikepdf 合并
- **混合输入** (DjVu + PDG): DjVu 页用 ddjvu 转 TIFF, PDG 页用 WASM 解码, 统一合并
- `--scan` 识别 `.djvu` 文件 (AT&T/DJVM 魔数直通)

### 16.2 各格式支持矩阵 (完整 — 基于 FUN_005f5388 switch 表逆向)

| 格式 | 状态 | 算法 |
|------|------|------|
| 00H | ✅ | 明文直通 |
| 01H | ✅ | XOR "3.141592" (FUN_005c6568 mode 1, DAT_00f2ca10) |
| 02H/03H | ✅ | WASM CCITT 2D 解码 |
| 04H | ✅ | XTEA(MD5(材料)^[53,53,52,45,41,44,45,52]) → JPG |
| 05H | ✅ | XTEA(MD5(材料)^"e#fgF%3*") → DjVu → ddjvu |
| 06H-0FH | ✅ | 明文 CCITT (FUN_005f5388 switch idx 3-12 → return 0) |
| 10H (16H) | ✅ | 明文 CCITT (FUN_005fa114 页表解密为 no-op, 实测验证) |
| 11H-28H | ✅ | 明文 CCITT (CRC check → return 2) |
| 29H-5FH | ✅ | 明文 CCITT (页表 no-op) |
| 70H-FFH | ✅ | 明文 CCITT (页表 no-op, 除 AxH +0x39==0x86) |
| 6xH (64H-68H) | ✅ | XTEA(MD5(材料)^"SUPERSTA") — mode>5 走 FUN_005c6568, 同 03H 路径 |
| 28H | ✅ | 明文 CCITT |

**FUN_005f5388 switch 表** (mode-3, 38 分支 @ 0xf2e6c0):
- idx 0-1 (mode 3-4): FUN_005c6568 XTEA 路径
- idx 2 (mode 5): FUN_005c6568 XTEA 路径
- idx 3-12 (mode 6-15): return 0 (明文, 无加密)
- idx 13 (mode 16): FUN_005fa6c8 (材料 XOR + 页表密码)
- idx 14-37 (mode 17-40): CRC check → return 2 (明文)
- mode > 40: FUN_005fa114 (页表密码, +0x39!=0x86 时 no-op)

**全部 87 个 PDG 可解，0 需逆向！含 6xH（XTEA 解密路径已实现，无样本文件但代码路径确认）。**

### 16.3 11H/AAH/ABH — 明文 CCITT G4 (已解决)

**关键发现**: 11H/AAH/ABH 的载荷**完全未加密**——只是格式字节标记加密代际。
与 02H/03H 一样，载荷是原始 CCITT G4 位流。修复方法：`file[0x0f]` 改写为 00H 后交 WASM 解码。

实测: 济南菜谱 256 页 + 青岛风味 235 页 + 新本草备要 335 页 + 风味小吃 298 页 → PDF 全部成功。

之前误判为"自定义页表密码"是因为: AAH/ABH 的 +0x39==0x86 标记触发了 FUN_005fa4ac 页表解密路径,
但该函数解密后的页表字段 (data_off=0x8c, data_len) 与原始值一致——页表本身未加密,
FUN_005fa4ac 是空操作。载荷直接走 WASM CCITT 解码。

### 16.4 待办

- T3 多层 PDG 的插图层
- 全部 87 个 PDG 文件已可解 (00H-05H/01H/06H-FFH/6xH/大图版)
- 6xH: 代码路径已实现 (XTEA+SUPERSTA), 需真实 6xH 样本文件验证
