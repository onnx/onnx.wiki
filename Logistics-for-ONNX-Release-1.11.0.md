# ONNX Release 1.11.0

**Release Manager:** Liqun Fu

**Target Release date:** Week of 01/31/2022

## Timetable
* 01/26 - Create [v1.11.0 release wiki](https://github.com/onnx/onnx/wiki/Logistics-for-ONNX-Release-1.11.0) with release schedule. (Done)
* 01/26+ - Document all [1.11.0 planned work items](https://github.com/onnx/onnx/milestone/TBD) for the release in this wiki. (In Progress)
* 01/31 - Code freeze. All PRs must be validated and merged by this date.
* 01/31+ - Validate all new ops with ORT. Flush CI/CD pipeline.
* 01/31+ - Resolve pipeline failures, if any, and integrate any critical late PRs.
* 01/31+ - Cut the release branch.
* 01/31+ - Create test packages. See [onnx v1.9.100](https://test.pypi.org/project/onnx/1.9.100/)
* 01/31+ - Request partner validation of test packages.
* 01/31+ - Complete ORT/partner/converters/community validation and approvals.
* 01/31+ - ONNX v1.11.0 release and announcements.

### References
* [Work items for ONNX 1.11.0](TBD)
* [Drafting ONNX Releases](https://github.com/onnx/onnx/blob/master/docs/OnnxReleases.md)


## Changelog

### Operator updates in ai.onnx opset 16
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| `GridSample` | Add new operator | (TBD) | https://github.com/onnx/onnx/pull/3557
| `Identity` | Add optional type support | (TBD) | https://github.com/onnx/onnx/pull/3607
| `If` | Add optional data type support for output | (TBD) | https://github.com/onnx/onnx/pull/3607
| `LeakyRelu` | Add bfloat16 type support | (TBD) | https://github.com/onnx/onnx/pull/3960
| `Loop` | Add optional data type support for initial value and output | (TBD) | https://github.com/onnx/onnx/pull/3607
| `PRelu` | Add bfloat16 type support | (TBD) | https://github.com/onnx/onnx/pull/3960
| `RoiAlign` | add an attribute coordinate_transformation_mode, correct the default behavior | (TBD) | https://github.com/onnx/onnx/pull/3625
| `Scan` | Add bfloat16 type support for output | (TBD) | https://github.com/onnx/onnx/pull/3960
| `ScatterElements` | Add reduction attribute | (TBD) | https://github.com/onnx/onnx/pull/3484
| `ScatterND` | Add reduction attribute | (TBD) | https://github.com/onnx/onnx/pull/3484
| `Where` | Extend Where op to permit bfloat16 types | (TBD) | https://github.com/onnx/onnx/pull/3738
| `GreaterOrEqual` | Add bfloat16 type support | (TBD) | https://github.com/onnx/onnx/pull/3960
| `LessOrEqual` | Add bfloat16 type support | (TBD) | https://github.com/onnx/onnx/pull/3960

### Operator updates in ai.onnx.ml opset 3
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| `TreeEnsembleClassifier` | support tensor as attributes | (TBD) | https://github.com/onnx/onnx/pull/3897
| `TreeEnsembleRegressor` | support tensor as attributes | (TBD) | https://github.com/onnx/onnx/pull/3897

### New functionality (TBD)

### Shape inference enhancements (TBD)

### Bugfixes and infrastructure improvements (TBD)

### Skipped PRs (DBT)

### TODO: Add manual verification into pipelines (FROM THE PREVIOUS RELEASE(S))
The following testing can be added into release pipelines after producing the wheel to let release manager be aware.
1. Test with the latest ORT with onnx/test/test_with_ort.py
2. Test with different versions of dependencies (protobuf, numpy). Take protobuf as an example: test with 3.11.3 and the latest one.

## Summary

### Work items
| Description | Owner | Status
|------------------------------|:------------:|:------------:|
| Run local sanity tests | Liqun Fu | NOT STARTED |
| Cut v1.11 release branch | Liqun FU | NOT STARTED |
| Validate PyPI test packages | Liqun Fu, Ashwini Khade, Jacky Chen | NOT STARTED |
| Partner validation of test packages | Various | NOT STARTED | 
| Validate Opset 16 with ORT | Liqun Fu | NOT STARTED |
| Create release summary | Liqun Fu | NOT STARTED |
| Publish ONNX v1.11.0 | Liqun Fu | |

### Partner validation requests
* [pytorch](https://github.com/pytorch/pytorch/issues/TBD)
* [onnx-tensorflow](https://github.com/onnx/onnx-tensorflow/issues/TBD)
* [tensorflow-onnx](https://github.com/onnx/tensorflow-onnx/issues/TBD)
* [sklearn-onnx](https://github.com/onnx/sklearn-onnx/issues/TBD)
* [onnxmltools](https://github.com/onnx/onnxmltools/issues/TBD)
* [keras-onnx](https://github.com/onnx/keras-onnx/issues/TBD)
* [onnx-tensort](https://github.com/onnx/onnx-tensorrt/issues/TBD)
* [onnx-coreml](https://github.com/onnx/onnx-coreml/issues/TBD)

## ONNX v1.11.0 Release Notes (TBD)


# Key Updates (TBD)

# Notes (TBD)

# Contributors (TBD)
