# ONNX Release 1.19.0

**Release Manager:** Yuan Yao (Nvidia)

## Timetable (plan)

* 7/21 - Create v1.19.0 release wiki (done)
* 7/31 - Cut the release branch named `rel-1.19.0` from `main` (done)
* 8/1 - Document key v1.19.0 changes for the release in this wiki (done)
* 8/1 - 1.19.0rc1 is at https://test.pypi.org/project/onnx/ (done)
* 8/1 - Issues at partner repos (done)
* 8/19 - 1.19.0rc3 is at https://test.pypi.org/project/onnx/ (done)
* TBD - Validation completion target for v1.19.0rc1. 



## Updated Op list:
Attention, Cast, CastLike, Constant, ConstantOfShape, DequantizeLinear, Flatten, Identity, If, Loop, Pad, QuantizeLinear, Reshape, Scan, Shape, Size, SplitToSequence, Squeeze, Swish, TensorScatter, TopK, Transpose, Unsqueeze.

## Key Updates:
* IR Version 12
  * Added FLOAT8E8M0 type
* Opset 24
  * Added Swish op
  * Added TensorScatter op and updated Attention op for in-place KV caching
  * Enabled FLOAT8E8M0 for QuantizeLinear, DequantizeLinear, Cast, CastLike, Constant, ConstantOfShape, Identity, Reshape, Shape, Size, If, Loop, Scan, Flatten, Pad, Squeeze, Unsqueeze, Transpose.
  * Enabled BF16 for TopK and SplitToSequence.
* Other
  * Python 3.14 support
  * Added dependency on ml-dtypes
  * `BUILD_ONNX_PYTHON` symbol is deprecated (we be removed for 1.20). Please, use `ONNX_BUILD_PYTHON` instead.


## Partner Repo issues:
* onnxruntime: https://github.com/microsoft/onnxruntime/issues/25648
* PyTorch: https://github.com/pytorch/pytorch/issues/159783
* tensorflow-onnx: https://github.com/onnx/tensorflow-onnx/issues/2406
* onnx-tensorrt: https://github.com/onnx/onnx-tensorrt/issues/1033
* sklearn-onnx: https://github.com/onnx/sklearn-onnx/issues/1207
* onnxconverter-common: https://github.com/microsoft/onnxconverter-common/issues/317
* onnxmltools: https://github.com/onnx/onnxmltools/issues/727
* spox: https://github.com/Quantco/spox/issues/241
* onnx-feedstock: https://github.com/conda-forge/onnx-feedstock/issues/133

