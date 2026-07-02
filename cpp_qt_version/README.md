# 工业读码识别系统 V2.0

模块化重构版本 — 支持 C++ Qt6 和 Python PyQt5 双平台。

## 功能特性

- **条码/QR码检测**：支持 QR Code、Code39、EAN13、DataMatrix 等主流格式
- **OCR 文字识别**：基于 Tesseract (C++) / EasyOCR (Python)
- **图像标注**：检测框 + 类型标签 + 置信度颜色编码
- **批量处理**：支持文件夹批量检测，统计识别率和耗时
- **CSV 导出**：一键导出所有检测结果
- **工业 HMI 风格**：蓝色渐变标题栏 + 浅色主题

## 项目结构

### C++ Qt6 版 (`cpp_qt_version/`)

```
cpp_qt_version/
├── CMakeLists.txt              # CMake 构建配置
├── main.cpp                    # 程序入口（支持 --screenshot）
├── src/
│   ├── ui/
│   │   ├── MainWindow.h/.cpp   # 主窗口
│   │   ├── TitleBar.h/.cpp     # 蓝色渐变标题栏
│   │   └── TypeDelegate.h/.cpp # 表格类型列色条 delegate
│   ├── core/
│   │   ├── DetectionResult.h   # 数据模型
│   │   ├── Detector.h/.cpp     # 条码/QR 检测 (ZXing)
│   │   ├── OcrEngine.h/.cpp    # OCR 引擎 (Tesseract)
│   │   └── ImageAnnotator.h/.cpp # 图像标注
│   └── utils/
│       ├── Config.h            # 配置常量集中管理
│       └── CsvExporter.h/.cpp  # CSV 导出
├── test_images/                # 测试图片
└── build_v2/                   # 构建输出
```

### Python PyQt5 版 (`python_pyqt_version/`)

```
python_pyqt_version/
├── main.py                     # 程序入口
├── config.py                   # 配置常量集中管理
├── core/
│   ├── __init__.py
│   ├── result.py               # DetectionResult 数据类
│   ├── detector.py             # 条码/QR 检测 (pyzbar)
│   ├── ocr_engine.py           # OCR 引擎 (EasyOCR)
│   └── annotator.py            # 图像标注
├── ui/
│   ├── __init__.py
│   ├── main_window.py          # 主窗口
│   ├── title_bar.py            # 蓝色渐变标题栏
│   ├── toolbar.py              # 工具栏
│   ├── result_table.py         # 结果表格 + 色条 Badge
│   ├── image_viewer.py         # 图像显示区
│   └── status_bar.py           # 状态栏
├── utils/
│   ├── __init__.py
│   └── csv_exporter.py         # CSV 导出
├── requirements.txt            # Python 依赖
├── run_tests.py                # 测试脚本
├── test_images/                # 测试图片
└── README.md                   # 本文件
```

## 构建与运行

### C++ Qt6

**依赖：**
- Qt 6 (`brew install qt`)
- OpenCV (`brew install opencv`)
- ZXing-Cpp (`brew install zxing-cpp`)
- Tesseract (`brew install tesseract`)

**构建：**
```bash
cd cpp_qt_version
mkdir build && cd build
cmake .. -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/qt/lib/cmake;/opt/homebrew/Cellar/zxing-cpp/3.0.2/lib/cmake/ZXing"
make -j4
```

**运行：**
```bash
./build/barcode_ocr_v2                              # GUI 模式
./build/barcode_ocr_v2 test_images/multi_codes.png  # 打开指定图片
QT_QPA_PLATFORM=offscreen ./build/barcode_ocr_v2 --screenshot test_images/multi_codes.png
```

### Python PyQt5

**依赖：**
```bash
pip install -r python_pyqt_version/requirements.txt
```

**运行：**
```bash
cd python_pyqt_version
python3 main.py                                    # GUI 模式
python3 main.py test_images/multi_codes.png        # 打开指定图片
QT_QPA_PLATFORM=offscreen python3 main.py --screenshot test_images/multi_codes.png
```

## 设计原则

| 原则 | 实现方式 |
|------|---------|
| **模块化** | 每文件 <300 行；UI/逻辑/数据严格分离 |
| **扩展性** | 检测器可扩展；Config 集中管理所有常量 |
| **可靠性** | 所有图像读取检查 empty；外部库调用 try-catch 包裹 |
| **易用性** | README 完整；requirements.txt 列全依赖；config 可配置 |

## 版本历史

- V1.0: 单文件版本
- V2.0: 模块化重构（当前版本）
