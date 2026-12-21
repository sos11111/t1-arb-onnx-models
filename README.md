# T1 ARB ONNX Models

11 ONNX files for T1 E.coli water-quality prediction, exported from Python models.

## Structure

- `01_XGBoost/` ~ `05_HistGradientBoosting/` : 5 models with all 7 X features (ions included)
- `無離子對照_no_ions/01` ~ `05` : 5 models with 4 non-ion X features
- `06_神經網絡_nn/nn.onnx` : neural network (7-16-8-1)

## Usage

Load with ONNX Runtime (Python `onnxruntime` or browser `onnxruntime-web`).
Input tensor name: `float_input`.
Output: `probabilities` (or `probability_tensor` for CatBoost).
