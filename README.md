# Industrial Barcode & OCR System — 工业读码识别系统

工业产品级读码识别系统，支持QR码/一维码/DataMatrix/OCR文字识别。C++ Qt6和Python PyQt5双版本，界面完全一致。

## 功能

### 条码检测
- QR Code（二维码）
- Code128 / Code39 / EAN13（一维条码）
- DataMatrix（DM码）

### OCR文字识别
- 产品序列号/日期/批次号提取
- 正则表达式匹配
- 置信度颜色编码（>90%绿色/80-90%黄色/<80%红色）

### 界面特性
- 蓝色渐变标题栏
- 工具栏主次按钮分级
- 表格色条Badge（QR蓝/条码橙/OCR绿）
- Tab标签页（结果/日志）
- 坐标追踪（鼠标XY+BGR）
- 操作缓存（缩略图历史回溯）
- 拖拽文件打开
- CSV导出

## 截图
![多码识别](screenshots/multi_codes.png)
![OCR识别](screenshots/ocr_text.png)

## C++ Qt6版本
```bash
mkdir build && cd build
cmake .. -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt/lib/cmake"
make -j4
./IndustrialBarcodeOCR
```

## Python PyQt5版本
```bash
pip install opencv-python pyqt5 pyzbar pylibdmtx easyocr pillow numpy
python3 main.py
```

## 测试覆盖（12项全通过）
| 测试项 | 结果 |
|--------|------|
| QR码（正面/旋转/模糊） | ✅ |
| Code128/Code39/EAN13 | ✅ |
| DataMatrix | ✅ |
| OCR（3行文字/低对比度） | ✅ |
| 多码同图（QR+条码+文字） | ✅ |
| 空白图边界测试 | ✅ |

## 技术栈
- C++ Qt6 + OpenCV + ZXing + Tesseract
- Python PyQt5 + OpenCV + pyzbar + pylibdmtx + easyocr

## License
MIT
