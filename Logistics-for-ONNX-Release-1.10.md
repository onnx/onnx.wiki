# ONNX Release 1.10.0

**Release Manager:** Rajeev Rao

**Target Release date:** Week of 07/31/21

## Timetable
* 07/09 - Create [v1.10.0 release wiki](https://github.com/onnx/onnx/wiki/Logistics-for-ONNX-Release-1.10) with release schedule. (Done)
* 07/09 - Document all planned work items for the release in wiki. See [#3490](https://github.com/onnx/onnx/issues/3490) for reference. (WIP)
* 07/15 - Code freeze. All PRs must be validated and merged by this date.
* 07/16 - Validate all new ops with ORT.
* 07/19 - Resolve pipeline failures, if any, and integrate any critical late PRs.
* 07/20 - Cut the release branch.
* 07/20 - Create test packages for partner validation.
* 07/30 - Complete ORT/partner/converters/community validation and approvals. Ready for release.
* 07/31 - ONNX v1.10.0 release and announcements.

## Enhancements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| [Symbolic shape inference](https://github.com/onnx/onnx/issues/3506) | | | |
| Symbolic shapes #1 - symbol generation | [#3518](https://github.com/onnx/onnx/pull/3518) | **Merged** | |
| Symbolic shapes #2 - data propagation | [#3551](https://github.com/onnx/onnx/pull/3551) | WIP | |
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
| Introduce `SparseTensor` type | [#3398](https://github.com/onnx/onnx/pull/3398) | **Merged** | |
| `NonZero` shape inference | [#3364](https://github.com/onnx/onnx/pull/3364) | **Merged** | |
| Opset 15 updates | | | |
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
| Add `bfloat16` Support to `Pow | [#3412](https://github.com/onnx/onnx/pull/3412 | **Merged** | |
| Add `Bernoulli` operator | [#3431](https://github.com/onnx/onnx/pull/3431) | **Merged** | Required for HuggingFace Transformer model export from ORTModule. |
| Accumulate for Scatter/Gather | [#3484](https://github.com/onnx/onnx/pull/3484) | Review | Ambiguity around handling of duplicated indices. Perhaps best separated into two PRs (spec clarification, support accumulate) |
| `CastLike` operator | [#3558](https://github.com/onnx/onnx/pull/3558) | Review | |
| `GridSampler` operator | [#3557](https://github.com/onnx/onnx/pull/3557) | Review | Popular, used in torch transformers. No known tf equivalent. Unsure if we should include this in 1.10 |
| New version converter tests | [#3344](https://github.com/onnx/onnx/pull/3344) | Review | Lot of interest in using version converters. Prefer to include in release. |
| Package improvements | | | |
| Add README contents to package description | [#3376](https://github.com/onnx/onnx/pull/3376) | **Merged** | |

## Bugfixes
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |
| Add new type constrains for variance and mean in `BatchNormalization` | [#3415](https://github.com/onnx/onnx/pull/3415) | **Merged** | |
| Specify population variance for `BatchNormalization` | [#3402](https://github.com/onnx/onnx/pull/3402) | **Merged** | |
| Always set the output of `Shape` to be rank-1 | [#3394](https://github.com/onnx/onnx/pull/3394) | **Merged** | Even when the input shape is unavailable, the output of Shape will always be a rank-1 vector. |
| `BatchNormalization` outputs updated for training mode | [#3379](https://github.com/onnx/onnx/pull/3379) | **Merged** | |
| Bugfix for proto utils and update checker error messages | [#3373](https://github.com/onnx/onnx/pull/3373) | **Merged**| |

|  | [#](https://github.com/onnx/onnx/pull/) | **Merged** | |

## Work items
| Desc | Owner | Status
|------------------------------|:------------:|:------------:|
|Validate opset 14 with ORT    | Ashwini Khade          | Done (need to close on training tests for batchnorm. Everything else done)|
|Validate Pypi test packages     | Jacky Chen\Michal\Ewa           | |
|Cut release branch     | Michal\Ewa          | Done |
|Validate release packages     |           | |
|Create release summary     | Ewa          | Done |

## Summary - operator updates for opset 14
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
|Hardswish | New function op | Done https://github.com/microsoft/onnxruntime/pull/7177 | https://github.com/onnx/onnx/pull/3332 
|Trilu | New Op | Done https://github.com/microsoft/onnxruntime/pull/7102 | https://github.com/onnx/onnx/pull/3291
|Reshape | Added new attribute allowzero to support numpy like behavior |Done https://github.com/microsoft/onnxruntime/pull/7177 | https://github.com/onnx/onnx/pull/3113 |
|BatchNorm | Added training mode attr and a few other updates |  Inference validations done. Training not started  | https://github.com/onnx/onnx/pull/3333
|GRU | Added support for batchwise operations |Done in a private branch | https://github.com/onnx/onnx/pull/3217 |
|LSTM | Added support for batchwise operations |Done in a private branch | https://github.com/onnx/onnx/pull/3217
|RNN | Added support for batchwise operations | Done in a private branch | https://github.com/onnx/onnx/pull/3217
|Identity | Add support for sequence data type |Done https://github.com/microsoft/onnxruntime/pull/7177 | https://github.com/onnx/onnx/pull/3366
|Add, Mul, Sub, Div | Added data types (uint8, int8, int16, uint16)| Done https://github.com/microsoft/onnxruntime/pull/7177 | https://github.com/onnx/onnx/pull/3334
|CumSum | Added data types | Done https://github.com/microsoft/onnxruntime/pull/7102 | https://github.com/onnx/onnx/pull/3195
|Relu | Added data types | Done https://github.com/microsoft/onnxruntime/pull/7102  | https://github.com/onnx/onnx/pull/3141


## TODO: Add manual verification into pipelines (Done)
The following testing can be added into release pipelines after producing the wheel to let release manager be aware.
1. Test with the latest ORT with onnx/test/test_with_ort.py
2. Test with different versions of dependencies (protobuf, numpy). Take protobuf as an example: test with 3.11.3 and the latest one.


## ONNX release notes template
_# Key Updates_

_## Opset version n_
_[call out new ops vs updated ops and functions]_

_## API_
_[any changes affecting ONNX APIs]_

_## Infrastructure_
_[any architectural or infra related changes, including CIs, tests, etc]_

_## Bug fixes_
_[list of notable bug fixes not covered in sections above]_

_# Notes_
_[known issues/workarounds, installation/usage changes, dependency updates, etc]_

_# Contributors_
_Thanks to these individuals for their contributions in this release:_
_[list of contributors during release period]_

