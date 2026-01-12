# 瑞孚-物理拟合AI模型 (RF-XDVNet v2)

## 项目简介

本项目是瑞孚公司开发的物理拟合AI模型，代号 RF-XDVNet v2。它旨在通过先进的机器学习技术，实现对特定物理参数（如压力、温度）的精确预测，并提供直观的预测结果。该模型主要用于单点和批量数据预测，适用于需要快速、准确获取物理属性的应用场景。

## 项目结构

```
Physics-Fitting-AI-Model/
├── bin/                  # 可执行文件，用于运行模型预测
│   └── RF-XDVNet_v2.exe  # Windows平台下的模型预测程序
├── model/                # 训练好的模型文件和相关配置
│   ├── domain.json       # 模型输入域定义
│   ├── meta.json         # 模型元数据
│   ├── nn_ref_points.npy # 神经网络参考点数据
│   ├── rf_xdvnet_v2.onnx # ONNX格式的模型文件
│   ├── rf_xdvnet_v2.onnx.data # ONNX模型相关数据
│   ├── scaler_x.json     # 输入数据归一化参数
│   └── scaler_y.json     # 输出数据归一化参数
├── examples/             # 示例输入和输出数据
│   ├── demo_input.csv    # 示例输入文件
│   ├── demo_input_pred.csv # 示例预测输出文件
│   └── input_template.csv # 输入文件模板
└── .gitignore            # Git版本控制忽略文件
└── README.md             # 项目说明文档
```

## 使用说明

本项目提供了一个 Windows 可执行程序 `RF-XDVNet_v2.exe`，支持单点预测和批量预测两种模式。

### 1. 单点预测模式

1. 运行 `bin/RF-XDVNet_v2.exe`，进入“单点预测”页面。
2. 在界面中输入 `P(bar)`（压力，单位 bar）和 `T(C)`（温度，单位摄氏度）的数值。
3. 点击“计算”按钮，程序将输出预测结果，包括 `x/D/V` 等物理量，以及 `valid`（是否在训练域内）、`nn_dist`（最近邻距离）和 `warning`（警告信息）。

### 2. 批量预测模式

1. 运行 `bin/RF-XDVNet_v2.exe`，进入“批量预测”页面。
2. **选择输入文件**：点击选择按钮，导入一个 CSV 或 Excel 格式的输入文件。
   - 输入文件必须包含压力和温度列。程序会优先识别以下列名：
     - `P_bar`, `T_C`
     - 或 `P (bar)`, `T(C)`
   - 您可以使用 `examples/input_template.csv` 作为模板来准备您的数据。
3. **选择输出路径**：程序默认会将预测结果保存到与输入文件相同的目录下，并自动在文件名后添加 `_pred.csv` 后缀。
4. 点击“开始预测”按钮，程序将处理输入文件并生成包含预测结果的 CSV 文件。

### 输出列说明

预测结果文件（无论是单点还是批量模式）的输出列固定为：

`P_bar, T_C, x_pred, D_pred_g_ml, V_pred_cSt, valid, nn_dist, warning`

- **`valid=1`**: 表示输入数据点位于模型的训练数据域内（基于标准化空间最近邻距离判断）。
- **`warning`**: 可能包含以下警告信息：
  - `LOWP_CENSORED`：表示输入压力过低（小于 0.01 bar）或在低压端被截断。
  - `EXTRAPOLATION`：表示输入数据点超出了模型的训练数据域，预测结果为域外外推，可能准确性较低。

## 模型文件 (`model/`)

`model/` 目录下包含了 RF-XDVNet v2 模型的部署文件和相关配置。核心模型文件 `rf_xdvnet_v2.onnx` 是 ONNX (Open Neural Network Exchange) 格式，这是一种开放标准，用于表示机器学习模型，方便在不同框架和硬件之间进行部署。其他文件如 `scaler_x.json` 和 `scaler_y.json` 存储了数据预处理和后处理所需的归一化参数，确保模型输入输出的正确性。

## 依赖

本项目主要通过提供的 `RF-XDVNet_v2.exe` 可执行文件运行，无需额外安装 Python 环境或依赖库。对于数据文件，支持标准的 CSV 和 Excel 格式。

## 贡献

欢迎对本项目进行贡献。请遵循以下步骤：
1. Fork 本仓库。
2. 创建新的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request。

## 许可证

本项目采用 MIT 许可证。详情请参阅 `LICENSE` 文件。

---

**作者**: Manus AI
**日期**: 2026年1月12日
