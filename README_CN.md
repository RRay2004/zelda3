# Zelda3 中文版

基於 [snesrev/zelda3](https://github.com/snesrev/zelda3) 的《薩爾達傳說：眾神的三角力量》C 語言重製版，新增完整中文支持。

## 特性

- 397 條對話全部翻譯為簡體中文
- 使用 [Ark Pixel 12px](https://github.com/TakWolf/ark-pixel-font) 像素字體（SIL OFL 開源協議），復古風格完美契合
- 藍色描邊 + 白色主體的雙色字體，與原版英文字體風格一致
- 1118 個 CJK 漢字，通過轉義前綴編碼，相容原有文本系統
- 支持 Mac 和 Nintendo Switch 雙平台

## 截圖

（待添加）

## 構建步驟

### 前置條件

- 美版 ROM 文件 `zelda3.sfc`（SHA256: `66871d66be19ad2c34c927d6b14cd8eb6fc3181965b6e517cb361f7316009cfb`）
- Python 3 + Pillow 庫：`pip install pillow`
- SDL2：`brew install sdl2`（macOS）

### Mac 構建

```bash
# 1. 將 ROM 放到項目根目錄
cp your_rom.sfc zelda3.sfc

# 2. 生成中文字體
python3 tools/generate_font_cn.py

# 3. 提取資源並生成中文資源包
cd assets && python3 restool.py --extract-from-rom --languages cn
cd ..

# 4. 編譯
make

# 5. 配置語言（編輯 zelda3.ini，設置 Language = cn）
# 6. 運行
./zelda3
```

### Nintendo Switch 構建

需要先安裝 [DevKitPro](https://devkitpro.org/wiki/Getting_Started)。

```bash
# 安裝 Switch 開發工具
sudo dkp-pacman -S switch-dev switch-sdl2 switch-tools

# 設置環境變數
export DEVKITPRO=/opt/devkitpro
export DEVKITA64=$DEVKITPRO/devkitA64
export PATH=$DEVKITPRO/tools/bin:$DEVKITPRO/devkitA64/bin:$PATH

# 清除 Mac 編譯產物（避免 VPATH 衝突）
make clean_obj

# 編譯 Switch 版本
cd src/platform/switch
make clean && make -j$(sysctl -n hw.ncpu)
# 輸出：zelda3.nro
```

### Switch 部署

將以下文件複製到 Switch SD 卡的 `/switch/zelda3/` 目錄：

| 文件 | 來源 |
|------|------|
| `zelda3.nro` | `src/platform/switch/zelda3.nro` |
| `zelda3_assets.dat` | 項目根目錄 |
| `zelda3.sfc` | 你的 ROM 文件 |
| `zelda3.ini` | 項目根目錄（設置 `Language = cn`） |

建議在 `zelda3.ini` 中設置 `ExtendedAspectRatio = 16:9` 以適配 Switch 螢幕。

通過 Homebrew Launcher 啟動即可。

## 技術實現

### 文本編碼

採用 EU 風格的"new"編碼格式：
- 位元組 0x00-0x6E：111 個單位元組字元（95 個 US 字母 + 16 個中文標點）
- 位元組 0x6F-0x73：轉義前綴，後跟 1 位元組 → CJK 字元索引（容量 1280 > 實際 1118）
- 0x7F：消息結束，0x80-0x87：控制命令（與 EU 相同）

### 字體渲染

- CJK 字元使用 16x16 像素，以 4 個 8x8 SNES 2BPP tile 儲存
- 像素值 1 = 藍色描邊（SNES 調色板顏色 1），像素值 2 = 白色主體（顏色 2）
- `dialogue_flags` 第 2 位（值 4）= 中文模式
- VWF（Variable Width Font）渲染，寬度上限 13px，每行約 12 個漢字

### 修改的文件

| 文件 | 說明 |
|------|------|
| `assets/text_compression.py` | LangCN 類，CJK 轉義編碼 |
| `assets/sprite_sheets.py` | 16x16 中文字體編碼，寬度表 |
| `assets/compile_resources.py` | CN 語言標誌位 |
| `src/messaging.c` | 中文文本解碼 + VWF 渲染 |
| `src/messaging.h` | 函數聲明 |
| `src/platform/switch/Makefile` | Switch 交叉編譯路徑修復 |

### 新增的文件

| 文件 | 說明 |
|------|------|
| `tools/generate_font_cn.py` | 中文字體生成器（含描邊） |
| `tables/dialogue_cn.txt` | 397 條中文對話翻譯 |
| `tables/font_cn.png` | 中文點陣圖字體（1134 字元） |
| `tables/ark-pixel-12px-zh_cn.otf` | Ark Pixel 像素字體 |
| `tables/FONT_LICENSE` | 字體 SIL OFL 許可證 |

## 許可證

本項目遵循 MIT 許可證，與原 zelda3 項目一致。

中文字體使用 [Ark Pixel](https://github.com/TakWolf/ark-pixel-font)，遵循 SIL Open Font License 1.1。

中文翻譯由 AI 生成。
