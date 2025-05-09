# ONNX Release 1.18.0

**Release Manager:** Ramakrishnan Sivakumar (AMD)

## Timetable (plan)

* 3/9 - Create v1.18.0 release wiki (done)
* 3/20 - Cut the release branch named `rel-1.18.0` from `main` (done)
* Next - Document key v1.18.0 changes for the release in this wiki
* 4/09 - 1.18.0rc1 is at https://test.pypi.org/project/onnx/ (done)
* 4/18 - Issues at partner repos (done)
* 4/29 - 1.18.0rc2 is at https://test.pypi.org/project/onnx/ (done)
* tbd: 5/2 - Validation completion target for v1.18.0rc1. 



## Updated Op list:
[Attention](https://onnx.ai/onnx/operators/onnx__Attention.html#attention-23), [Cast](https://onnx.ai/onnx/operators/onnx__Cast.html#cast-23), [CastLike](https://onnx.ai/onnx/operators/onnx__CastLike.html#castlike-23), [Constant](https://onnx.ai/onnx/operators/onnx__Constant.html#constant-23), [ConstantOfShape](https://onnx.ai/onnx/operators/onnx__ConstantOfShape.html#constantofshape-23), [DequantizeLinear](https://onnx.ai/onnx/operators/onnx__DequantizeLinear.html#dequantizelinear-23), [Flatten](https://onnx.ai/onnx/operators/onnx__Flatten.html#flatten-23), [Identity](https://onnx.ai/onnx/operators/onnx__Identity.html#identity-23), [If](https://onnx.ai/onnx/operators/onnx__If.html#if-23), [Loop](https://onnx.ai/onnx/operators/onnx__Loop.html#loop-23), [Pad](https://onnx.ai/onnx/operators/onnx__Pad.html#pad-23), [QuantizeLinear](https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html#quantizelinear-23), [RMSNormalization](https://onnx.ai/onnx/operators/onnx__RMSNormalization.html#rmsnormalization-23), [Reshape](https://onnx.ai/onnx/operators/onnx__Reshape.html#reshape-23), [RotaryEmbedding](https://onnx.ai/onnx/operators/onnx__RotaryEmbedding.html#rotaryembedding-23), [Scan](https://onnx.ai/onnx/operators/onnx__Scan.html#scan-23), [Shape](https://onnx.ai/onnx/operators/onnx__Shape.html#shape-23), [Size](https://onnx.ai/onnx/operators/onnx__Size.html#size-23), [Squeeze](https://onnx.ai/onnx/operators/onnx__Squeeze.html#squeeze-23), [Transpose](https://onnx.ai/onnx/operators/onnx__Transpose.html#transpose-23), [Unsqueeze](https://onnx.ai/onnx/operators/onnx__Unsqueeze.html#unsqueeze-23)

## Key Updates:
* IR Version 11
  * Added FLOAT4E2M1 and multi-device configuration support
  * Relaxed naming requirements (https://github.com/onnx/onnx/pull/6652)
* Opset 23
* Python support
  * Support Python 3.13
  * Experimental support for Python 3.13t (Windows, Mac)
  * Removed support for Python 3.8
  * Windows Arm64

### Operator deprecation
* GroupNormalization-18 is now deprecated and replaced by GroupNormalization-23 due to an incorrect definition ([#6358](https://github.com/onnx/onnx/pull/6358))

### Build
* Minimum protobuf version is upgraded to v25.1
* A new option ONNX_BUILD_CUSTOM_PROTOBUF was added for CMAKE (https://github.com/onnx/onnx/pull/6495)

### Python API
* onnx.save now raise when an external data file already exists (https://github.com/onnx/onnx/pull/6497)
* All type casting functions are deprecated (https://github.com/onnx/onnx/pull/6639)

## Partner Repo issues:

- [Onnxruntime](https://github.com/microsoft/onnxruntime/issues/24468), [PyTorch](https://github.com/pytorch/pytorch/issues/151681), [tensorflow-onnx](https://github.com/onnx/tensorflow-onnx/issues/2390), [onnx-tensorrt](https://github.com/onnx/onnx-tensorrt/issues/1023), [sklearn-onnx](https://github.com/onnx/sklearn-onnx/issues/1176), [onnx-convertercommon](https://github.com/microsoft/onnxconverter-common/issues/311), [onnxmltools](https://github.com/onnx/onnxmltools/issues/712), [spox](https://github.com/Quantco/spox/issues/211), [onnx-feedstock](https://github.com/conda-forge/onnx-feedstock/issues/127)