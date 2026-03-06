# ONNX Release 1.21.0

**Release Manager:** Sunny Anand (IBM)

## Timetable (plan)

* 02/17 - Create v1.21.0 release wiki
* 02/25 - Cut the release branch named `rel-1.21.0` from `main`
* 02/28 - Document key v1.21.0 changes for the release in this wiki
* 03/09 - 1.21.0rc1 is at https://pypi.org/project/onnx/
* 03/14 - Issues at partner repos
* 03/20 - 1.21.0rc2 is at https://pypi.org/project/onnx/
* 04/1 - Validation completion target for v1.21.0. 

## Updated Op list:

[BitCast](https://onnx.ai/onnx/operators/onnx__BitCast.html#bitcast-26), [CumProd](https://onnx.ai/onnx/operators/onnx__CumProd.html#cumprod-26)

## Key Updates:

### Breaking Changes and Deprecations
NONE

### Spec and Operator
* Clarify DFT behavior when inverse=True and onesided=True (irfft) ([#7574](https://github.com/onnx/onnx/pull/7574))
* Fix Div integer semantics to use trunc division ([#7585](https://github.com/onnx/onnx/pull/7585))
* Fix default attribute values in shape inference ([#7602](https://github.com/onnx/onnx/pull/7602))
* Specify 0/0 case in LpNormalization ([#7618](https://github.com/onnx/onnx/pull/7618))
* Clarify NonMaxSuppression IoU threshold uses strict comparison ([#7619](https://github.com/onnx/onnx/pull/7619))
* Relax model domain requirement from MUST to SHOULD ([#7668](https://github.com/onnx/onnx/pull/7668))
* shape_inference: Validate expected size of scalar tensor in ParseData ([#7675](https://github.com/onnx/onnx/pull/7675))
* Add version converter adapters for opset 15, 16, 17, 18 ([#7677](https://github.com/onnx/onnx/pull/7677))


### Reference Implementation
* Vectorize sigmoid op implementation ([7556](https://github.com/onnx/onnx/pull/7556))



### Utilities and Tools
NONE

### Build, CI and Tests
* Fix create_releases.yml ([#7605](https://github.com/onnx/onnx/pull/7605))
* Improve external data file handling ([#7686](https://github.com/onnx/onnx/pull/7686))
* Improve external data file handling - onnx.load ([#7717](https://github.com/onnx/onnx/pull/7717))
* Update check_urls.yml ([#7716](https://github.com/onnx/onnx/pull/7716))


### Documentation
* remove link for check_urls action ([#7713](https://github.com/onnx/onnx/pull/7713))


## Partner Repo issues:
* onnxruntime: https://github.com/microsoft/onnxruntime/issues/26520
* PyTorch: https://github.com/pytorch/pytorch/issues/167284
* spox: https://github.com/Quantco/spox/issues/257
