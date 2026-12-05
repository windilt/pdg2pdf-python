# pdg2pdf — 超星 PDG 电子书转 PDF 工具

将超星 (Chaoxing) PDG 格式电子书转换为标准 PDF，支持全部已知 PDG 加密格式、DjVu、ZIP 压缩包。

## 功能

- **全格式支持**：00H–FFH 全部 PDG 格式（含 01H XOR、02H/03H CCITT、04H JPG、05H DjVu、06H–FFH 明文、6xH XTEA）
- **DjVu 支持**：单页/多页 DjVu 文件、压缩包内 DjVu、混合 DjVu+PDG
- **ZIP 加密包**：内置 ~700 条常用密码自动匹配，支持手动指定密码
- **格式侦察** (`--scan`)：扫描目录/压缩包，报告每个文件格式与可解性
- **批量转换**：目录扫描、通配符、多线程并发 (`-w N`)
- **无损输出**：CCITT G4 / JPEG / DjVu 直通，img2pdf 极速封装

## 安装

```bash
# 依赖
pip install pillow img2pdf pikepdf tqdm wasmtime

# DjVu 解码 (可选, 05H 格式需要)
pacman -S djvulibre    # Arch
# apt install djvulibre-bin    # Debian/Ubuntu
```

## 用法

```bash
# 单本转换
python pdg2pdf.py book.zip                    # ZIP 压缩包
python pdg2pdf.py book.zip -p 28zrs          # 指定 ZIP 密码
python pdg2pdf.py ./book_folder/             # 文件夹
python pdg2pdf.py 000001.pdg                 # 单页 PDG
python pdg2pdf.py book.djvu                  # DjVu 文件

# 批量转换
python pdg2pdf.py *.zip -o ./output/         # 批量 ZIP
python pdg2pdf.py -b ./books/ -r -w 4        # 递归扫描, 4 线程

# 格式侦察
python pdg2pdf.py --scan ./books/ -r         # 扫描报告

# 高级选项
python pdg2pdf.py book.zip --dpi 300         # 渲染 DPI
python pdg2pdf.py book.zip --no-fit-width   # 禁用页宽对齐
python pdg2pdf.py book.zip --no-prompt       # 禁止交互询问密码
```

## 格式支持矩阵

| 格式 | 加密 | 解码方式 |
|------|------|---------|
| 00H | 无 | 明文直通 |
| 01H | XOR "3.141592" | 异或解密 |
| 02H/03H | 无 | WASM CCITT 2D 解码 |
| 04H | XTEA | 解密 → JPG 直通 |
| 05H | XTEA | 解密 → DjVu → ddjvu → TIFF |
| 06H–0FH | 无 | WASM CCITT |
| 10H | 无 (页表 no-op) | WASM CCITT |
| 11H–28H | 无 | WASM CCITT |
| 29H–5FH | 无 | WASM CCITT |
| 6xH | XTEA | 解密 → WASM |
| 70H–FFH | 无 | WASM CCITT |
| 大图版 | 无 | JPG/PNG 直通 |

## 原理

PDG 是超星电子书格式，每页一个 `.pdg` 文件。文件头以格式字节 (`+0x0F`) 标记加密代际：

- **明文格式** (00H/02H/03H/06H–FFH)：载荷为原始 CCITT G4 位流或标准图像
- **XTEA 加密** (04H/05H/6xH)：密钥 = MD5(文件[0x40:0x70] 48字节密钥材料)，按格式 XOR 固定密钥后 XTEA 解密
- **简单 XOR** (01H)：密钥 = "3.141592"

CCITT G4 位流由内嵌 WASM 引擎 (`pdg-decoder.wasm`) 解码为标准 TIFF。

详细逆向分析见 [docs/analysis-report.md](docs/analysis-report.md)。

## 文件

| 文件 | 说明 |
|------|------|
| `pdg2pdf.py` | 主程序 |
| `pdg-decoder.wasm` | CCITT 2D 解码引擎 (WASM) |
| `docs/逆向分析报告.md` | 完整逆向分析报告 |

## 许可

GPL-3.0
