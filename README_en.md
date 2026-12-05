# pdg2pdf — Chaoxing PDG to PDF Converter

Convert Chaoxing (超星) PDG ebooks to standard PDF. Supports all known PDG encryption formats, DjVu, and ZIP archives.

## Features

- **All PDG formats**: 00H–FFH including 01H XOR, 02H/03H CCITT, 04H JPG, 05H DjVu, 06H–FFH plaintext, 6xH XTEA
- **DjVu support**: Single/multi-page DjVu files, DjVu in ZIP archives, mixed DjVu+PDG
- **Encrypted ZIP**: Built-in ~700 common passwords with auto-matching, manual password support
- **Format scanner** (`--scan`): Scan directories/archives, report each file's format and decryptability
- **Batch conversion**: Directory scanning, wildcards, multi-threaded (`-w N`)
- **Lossless output**: CCITT G4 / JPEG / DjVu passthrough, img2pdf fast packaging

## Installation

```bash
# Dependencies
pip install pillow img2pdf pikepdf tqdm wasmtime

# DjVu decoder (optional, needed for 05H format)
pacman -S djvulibre    # Arch
# apt install djvulibre-bin    # Debian/Ubuntu
```

## Usage

```bash
# Single book
python pdg2pdf.py book.zip                    # ZIP archive
python pdg2pdf.py book.zip -p 28zrs           # Specify ZIP password
python pdg2pdf.py ./book_folder/              # Directory
python pdg2pdf.py 000001.pdg                 # Single PDG page
python pdg2pdf.py book.djvu                  # DjVu file

# Batch conversion
python pdg2pdf.py *.zip -o ./output/         # Batch ZIP
python pdg2pdf.py -b ./books/ -r -w 4        # Recursive scan, 4 threads

# Format scanner
python pdg2pdf.py --scan ./books/ -r         # Scan report

# Advanced options
python pdg2pdf.py book.zip --dpi 300         # Render DPI
python pdg2pdf.py book.zip --no-fit-width    # Disable width alignment
python pdg2pdf.py book.zip --no-prompt       # Disable password prompt
```

## Format Support Matrix

| Format | Encryption | Decoding |
|--------|-----------|---------|
| 00H | None | Plaintext passthrough |
| 01H | XOR "3.141592" | XOR decrypt |
| 02H/03H | None | WASM CCITT 2D decode |
| 04H | XTEA | Decrypt → JPG passthrough |
| 05H | XTEA | Decrypt → DjVu → ddjvu → TIFF |
| 06H–0FH | None | WASM CCITT |
| 10H | None (page table no-op) | WASM CCITT |
| 11H–28H | None | WASM CCITT |
| 29H–5FH | None | WASM CCITT |
| 6xH | XTEA | Decrypt → WASM |
| 70H–FFH | None | WASM CCITT |
| Large image | None | JPG/PNG passthrough |

## How It Works

PDG is the Chaoxing ebook format, one `.pdg` file per page. The header format byte (`+0x0F`) marks the encryption generation:

- **Plaintext formats** (00H/02H/03H/06H–FFH): Payload is raw CCITT G4 bitstream or standard image
- **XTEA encrypted** (04H/05H/6xH): Key = MD5(file[0x40:0x70] 48-byte key material), XOR format-specific key, then XTEA decrypt
- **Simple XOR** (01H): Key = "3.141592"

CCITT G4 bitstreams are decoded by an embedded WASM engine (`pdg-decoder.wasm`) to standard TIFF.

See [docs/analysis-report.md](docs/analysis-report.md) for the full reverse engineering report.

## Files

| File | Description |
|------|-------------|
| `pdg2pdf.py` | Main program |
| `pdg-decoder.wasm` | CCITT 2D decode engine (WASM) |
| `docs/analysis-report.md` | Full reverse engineering report |

## License

GPL-3.0
