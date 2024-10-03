# ONNX Release 1.17.0

**Release Manager:** Raghavan Naresh Sarangapani

**Release date**: 10/01/2024

## Timetable (plan)

* 08/05 - Create [v1.17.0 release wiki](https://github.com/onnx/onnx/wiki/Logistics-for-ONNX-Release-1.17.0) with release schedule. (done)
* 08/20 - Create main-1.17.0-prep branch and update version changes (done)
* 08/16 - Document key v1.17.0 changes for the release in this wiki. (done)
* 08/20 - Cut the release branch named `rel-1.17.0` from `main`
    * All PRs with [1.17 milestone](https://github.com/onnx/onnx/pulls?q=is%3Apr+is%3Aopen+milestone%3A1.17+) must be validated and merged by this date. (done)
    * Only bug / regression fixes allowed in `rel-1.17.0` after branch cut
    * 08/20 - create a pr to set VERSION_NUMBER content: 1.17.0rc1 and merge to `rel-1.17.0` branch (done)
    * 08/20 - create a pr to bump VERSION_NUMBER to 1.18.0 in `main` branch (done)
        * opset version will be bumped up once new/updated ops are added.
    * 09/04 - Resolve all test failures in `rel-1.17.0` branch . (done)

* 09/10 - Create test packages for v1.17.0rc1 and upload to TestPyPi (done)
* 09/12 - Open issues on external repos for v1.17.0rc1 integration and testing (done)
* 09/27 - Validation completion target for v1.17.0rc1. (done)
* Once validation is completed: (dates tentative based validation completion)
    * 09/28 - create a pr to set VERSION_NUMBER content: 1.17.0 and merge to `rel-1.17.0` branch (done)
    * 10/01 - 1.17.0 Official Release (done)
* Post release steps : 
    * 10/01 - merge `rel-1.17.0` into `main` branch (in-progress)
    * 10/01 - Remove old onnx-weekly packages (in-progress)
    * 10/02 - Setup conda-forge packages (in-progress)

### References
* [Drafting ONNX Releases](https://github.com/onnx/onnx/blob/master/docs/OnnxReleases.md)

## Changelog

### Key Updates
* `ai.onnx` Opset 22
    * Update to support bfloat16:
         * [Acos](https://onnx.ai/onnx/operators/onnx__Acos.html#acos-22), [Acosh](https://onnx.ai/onnx/operators/onnx__Acosh.html#acosh-22), [Asin](https://onnx.ai/onnx/operators/onnx__Asin.html#asin-22), [Asinh](https://onnx.ai/onnx/operators/onnx__Asinh.html#asinh-22), [Atan](https://onnx.ai/onnx/operators/onnx__Atan.html#atan-22), [Atanh](https://onnx.ai/onnx/operators/onnx__Atanh.html#atanh-22), [AveragePool](https://onnx.ai/onnx/operators/onnx__AveragePool.html#averagepool-22), [Bernoulli](https://onnx.ai/onnx/operators/onnx__Bernoulli.html#bernoulli-22), [Conv](https://onnx.ai/onnx/operators/onnx__Conv.html#conv-22), [ConvTranspose](https://onnx.ai/onnx/operators/onnx__ConvTranspose.html#convtranspose-22), [Cos](https://onnx.ai/onnx/operators/onnx__Cos.html#cos-22), [Cosh](https://onnx.ai/onnx/operators/onnx__Cosh.html#cosh-22), [DeformConv](https://onnx.ai/onnx/operators/onnx__DeformConv.html#deformconv-22), [Det](https://onnx.ai/onnx/operators/onnx__Det.html#det-22), [Dropout](https://onnx.ai/onnx/operators/onnx__Dropout.html#dropout-22), [Elu](https://onnx.ai/onnx/operators/onnx__Elu.html#elu-22), [EyeLike](https://onnx.ai/onnx/operators/onnx__EyeLike.html#eyelike-22), [GRU](https://onnx.ai/onnx/operators/onnx__GRU.html#gru-22), [GlobalAveragePool](https://onnx.ai/onnx/operators/onnx__GlobalAveragePool.html#globalaveragepool-22), [GlobalLpPool](https://onnx.ai/onnx/operators/onnx__GlobalLpPool.html#globallppool-22), [GlobalMaxPool](https://onnx.ai/onnx/operators/onnx__GlobalMaxPool.html#globalmaxpool-22), [GridSample](https://onnx.ai/onnx/operators/onnx__GridSample.html#gridsample-22), [HardSigmoid](https://onnx.ai/onnx/operators/onnx__HardSigmoid.html#hardsigmoid-22), [HardSwish](https://onnx.ai/onnx/operators/onnx__HardSwish.html#hardswish-22), [InstanceNormalization](https://onnx.ai/onnx/operators/onnx__InstanceNormalization.html#instancenormalization-22), [LSTM](https://onnx.ai/onnx/operators/onnx__LSTM.html#lstm-22), [LpNormalization](https://onnx.ai/onnx/operators/onnx__LpNormalization.html#lpnormalization-22), [LpPool](https://onnx.ai/onnx/operators/onnx__LpPool.html#lppool-22), [MaxPool](https://onnx.ai/onnx/operators/onnx__MaxPool.html#maxpool-22), [MaxRoiPool](https://onnx.ai/onnx/operators/onnx__MaxRoiPool.html#maxroipool-22), [MaxUnpool](https://onnx.ai/onnx/operators/onnx__MaxUnpool.html#maxunpool-22), [Mish](https://onnx.ai/onnx/operators/onnx__Mish.html#mish-22), [Multinomial](https://onnx.ai/onnx/operators/onnx__Multinomial.html#multinomial-22), [NegativeLogLikelihoodLoss](https://onnx.ai/onnx/operators/onnx__NegativeLogLikelihoodLoss.html#negativeloglikelihoodloss-22), [RNN](https://onnx.ai/onnx/operators/onnx__RNN.html#rnn-22), [RandomNormal](https://onnx.ai/onnx/operators/onnx__RandomNormal.html#randomnormal-22), [RandomNormalLike](https://onnx.ai/onnx/operators/onnx__RandomNormalLike.html#randomnormallike-22), [RandomUniform](https://onnx.ai/onnx/operators/onnx__RandomUniform.html#randomuniform-22), [RandomUniformLike](https://onnx.ai/onnx/operators/onnx__RandomUniformLike.html#randomuniformlike-22), [RoiAlign](https://onnx.ai/onnx/operators/onnx__RoiAlign.html#roialign-22), [Round](https://onnx.ai/onnx/operators/onnx__Round.html#round-22), [Selu](https://onnx.ai/onnx/operators/onnx__Selu.html#selu-22), [Sin](https://onnx.ai/onnx/operators/onnx__Sin.html#sin-22), [Sinh](https://onnx.ai/onnx/operators/onnx__Sinh.html#sinh-22), [Softplus](https://onnx.ai/onnx/operators/onnx__Softplus.html#softplus-22), [Softsign](https://onnx.ai/onnx/operators/onnx__Softsign.html#softsign-22), [Tan](https://onnx.ai/onnx/operators/onnx__Tan.html#tan-22), [ThresholdedRelu](https://onnx.ai/onnx/operators/onnx__ThresholdedRelu.html#thresholdedrelu-22)
* Support for numpy >= 2.0

### New operators introduced in ai.onnx opset 22
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Operator updates in ai.onnx opset 22
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| Acos | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Acosh | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Asin | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Asinh | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Atan | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Atanh | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| AveragePool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Bernoulli | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Conv | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| ConvTranspose | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Cos | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Cosh | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| DeformConv | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Det | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Dropout | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Elu | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| EyeLike | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| GRU | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| GlobalAveragePool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| GlobalLpPool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| GlobalMaxPool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| GridSample | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| HardSigmoid | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| HardSwish | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| InstanceNormalization | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| LSTM | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| LpNormalization | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| LpPool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| MaxPool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| MaxRoiPool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| MaxUnpool | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Mish | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Multinomial | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| NegativeLogLikelihoodLoss | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| RNN | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| RandomNormal | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| RandomNormalLike | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| RandomUniform | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| RandomUniformLike | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| RoiAlign | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Round | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Selu | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Sin | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Sinh | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Softplus | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Softsign | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| Tan | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:
| ThresholdedRelu | Support bfloat16 ||[#6099](https://github.com/onnx/onnx/pull/6099)|:

### Function updates in ai.onnx opset 22
| Function Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### New operators introduced in ai.onnx.ml opset 5
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Operator updates in ai.onnx.ml opset 5
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Bugfixes and infrastructure improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Fix Check URLs errors (#5972) | [5972](https://github.com/onnx/onnx/pull/5972) | |
| Use CMAKE_PREFIX_PATH in finding libprotobuf (#5975) | [5975](https://github.com/onnx/onnx/pull/5975) | |
| Bump main VERSION_NUMBER to 1.17.0 (#5968) | [5968](https://github.com/onnx/onnx/pull/5968) | |
| Fix source and pip tar.gz builds on s390x systems (#5984) | [5984](https://github.com/onnx/onnx/pull/5984) | |
| Fix unique_name (#5992) | [5992](https://github.com/onnx/onnx/pull/5992) | |
| Fix SegFault bug in shape inference (#5990) | [5990](https://github.com/onnx/onnx/pull/5990) | |
| Fix onnx.compose when connecting subgraphs (#5991) | [5991](https://github.com/onnx/onnx/pull/5991) | |
| Fix conversion from split 11 to split 18 (#6020) | [6020](https://github.com/onnx/onnx/pull/6020) | |
| Update error messages for NegativeLogLikelihoodLoss inference function (#6021) | [6021](https://github.com/onnx/onnx/pull/6021) | |
| Generalize input/output number check in shape inference (#6005) | [6005](https://github.com/onnx/onnx/pull/6005) | |
| Replace rank inference with shape inference for Einsum op (#6010) | [6010](https://github.com/onnx/onnx/pull/6010) | |
| build from source instruction with latest cmake change (#6038) | [6038](https://github.com/onnx/onnx/pull/6038) | |
| Handle OneHot's depth value during shape inference (#5963) | [5963](https://github.com/onnx/onnx/pull/5963) | |
| Not to install cmake in pyproject.toml on Windows (#6045) | [6045](https://github.com/onnx/onnx/pull/6045) | |
| fix a skipped shape infer code (#6049) | [6049](https://github.com/onnx/onnx/pull/6049) | |
| Include the ".onnxtext" extension in supported serialization format (#6051) | [6051](https://github.com/onnx/onnx/pull/6051) | |
| Allow ReferenceEvaluator to return intermediate results (#6066) | [6066](https://github.com/onnx/onnx/pull/6066) | |
| Fix 1 typo in numpy_helper.py (#6041) | [6041](https://github.com/onnx/onnx/pull/6041) | |
| Remove benchmarking code (#6076) | [6076](https://github.com/onnx/onnx/pull/6076) | |
| Prevent crash on import after GCC 8 builds (#6048) | [6048](https://github.com/onnx/onnx/pull/6048) | |
| Check graph outputs are defined (#6083) | [6083](https://github.com/onnx/onnx/pull/6083) | |
| Enable additional ruff rules (#6032) | [6032](https://github.com/onnx/onnx/pull/6032) | |
| Add missing shape inference check for DequantizeLinear (#6080) | [6080](https://github.com/onnx/onnx/pull/6080) | |
| Add bfloat16 to all relevant ops (#6099) | [6099](https://github.com/onnx/onnx/pull/6099) | |
| fix(ci): install python dependencies with --only-binary :all: in manylinux (#6120) | [6120](https://github.com/onnx/onnx/pull/6120) | |
| fix: install google-re2 with --only-binary option (#6129) | [6129](https://github.com/onnx/onnx/pull/6129) | |
| Specify axis parameter for DequantizeLinear when input rank is 1 (#6095) | [6095](https://github.com/onnx/onnx/pull/6095) | |
| Pin onnxruntime to 1.17.3 for release CIs (#6143) | [6143](https://github.com/onnx/onnx/pull/6143) | |
| Fix INT4 TensorProto byte size is 5x larger than expected with negative values (#6161) | [6161](https://github.com/onnx/onnx/pull/6161) | |
| Mitigate tarball directory traversal risks (#6164) | [6164](https://github.com/onnx/onnx/pull/6164) | |
| Fix reference implementation for ScatterND with 4D tensors (#6174) | [6174](https://github.com/onnx/onnx/pull/6174) | |
| Addition of group > 1 in test and in backend for ConvTranspose (#6175) | [6175](https://github.com/onnx/onnx/pull/6175) | |
| Support for bfloat16 for binary, unary operators in reference implementation (#6166) | [6166](https://github.com/onnx/onnx/pull/6166) | |
| Refactor windows workflow to work on standard windows (#6190) | [6190](https://github.com/onnx/onnx/pull/6190) | |
| Fix a few crashes while running shape inference (#6195) | [6195](https://github.com/onnx/onnx/pull/6195) | |
| Update onnx to work with numpy>=2.0 (#6196) | [6196](https://github.com/onnx/onnx/pull/6196) | |
| Use sets to improve performance of dfs search (#6213) | [6213](https://github.com/onnx/onnx/pull/6213) | |
| Upgrade reuse to v4.0.0 (#6216) | [6216](https://github.com/onnx/onnx/pull/6216) | |
| Makes to_array, from_array support custom numpy dtype, support float16 type in parser (#6170) | [6170](https://github.com/onnx/onnx/pull/6170) | |
| Handle functions in external data helper (#6233) | [6233](https://github.com/onnx/onnx/pull/6233) | |
| Refactor safe extract method to fix issue 6215 (#6222) | [6222](https://github.com/onnx/onnx/pull/6222) | |
| move examples dir (#6230) | [6230](https://github.com/onnx/onnx/pull/6230) | |
| Use MACOSX_DEPLOYMENT_TARGET=12.0 for macOS wheels (#6242) | [6242](https://github.com/onnx/onnx/pull/6242) | |
| Handle the optional input in infer_node_outputs (#6250) | [6250](https://github.com/onnx/onnx/pull/6250) | |
| Add check on dimensions in Gemm opset 6 (#6217) | [6217](https://github.com/onnx/onnx/pull/6217) | |
| Update broken URLs (#6255) | [6255](https://github.com/onnx/onnx/pull/6255) | |
| The latest protobuf pkg 5.28.0 is failing on Windows. use the one pre… (#6342) | [6342](https://github.com/onnx/onnx/pull/6342) | |
| Remove unused variables (#6303) | [6303](https://github.com/onnx/onnx/pull/6303) | |

### Test improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Migrate CI to use Github Actions (#6075) | [6075](https://github.com/onnx/onnx/pull/6075) | |
| Add shape inference test for custom op (#6068) | [6068](https://github.com/onnx/onnx/pull/6068) | |
| chore(ci): build and test macOS universal2 wheels on macOS arm64 (#6117) | [6117](https://github.com/onnx/onnx/pull/6117) | |
| Fix input names for quantize/dequantize ONNX backend tests (#6122) | [6122](https://github.com/onnx/onnx/pull/6122) | |
| Verify model deletion after testing (#6127) | [6127](https://github.com/onnx/onnx/pull/6127) | |
| Better name for Github Action and fix Windows build on CI (#6173) | [6173](https://github.com/onnx/onnx/pull/6173) | |
| Fix CI on Windows 3.12 (#6179) | [6179](https://github.com/onnx/onnx/pull/6179) | |
| Rename test name with duplicated names, add logic to check it does not happen again (#6194) | [6194](https://github.com/onnx/onnx/pull/6194) | |

### Documentation updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Fix typos in the comments and documentation (#5944) | [5944](https://github.com/onnx/onnx/pull/5944) | |
| Add more partner projects to be notified about new releases (#6042) | [6042](https://github.com/onnx/onnx/pull/6042) | |
| Update release process documentation (#6043) | [6043](https://github.com/onnx/onnx/pull/6043) | |
| Update CI pipeline README (#6086) | [6086](https://github.com/onnx/onnx/pull/6086) | |
| Add/Format License/Copyright headers (#6128) | [6128](https://github.com/onnx/onnx/pull/6128) | |
| Add alternative approach in ONNX converter section (#6188) | [6188](https://github.com/onnx/onnx/pull/6188) | |
| Update minor reuse stuff (#6221) | [6221](https://github.com/onnx/onnx/pull/6221) | |
| Handle functions in external data helper (#6233) | [](https://github.com/onnx/onnx/pull/6233) | |
| typo: Update OnnxReleases.md (#6231) | [6231](https://github.com/onnx/onnx/pull/6231) | |
| Add the missing python api docs (#6237) | [6237](https://github.com/onnx/onnx/pull/6237) | |
| ExternalData - On Windows document proper offset for memory mapping support (#6247) | [6247](https://github.com/onnx/onnx/pull/6247) | |
| Fix main url checks (#6312) | [6312](https://github.com/onnx/onnx/pull/6312) | |

### Security updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| a) add license/Copyright header, b) add missing TopLevel Security (#6184) | [6184](https://github.com/onnx/onnx/pull/6184) | |

### Deprecation notice

### Partner validation requests
#### Status updated on 10/03/2024 - 16:15 GMT
| Repository | Issue Link | PR Link | Validation status  
|---------|:-------------------------:|:------------:|:------------:|
| [conda-forge/onnx-feedstock](https://github.com/conda-forge/onnx-feedstock) | | [123](https://github.com/conda-forge/onnx-feedstock/pull/123) | PR checks passed , awaiting review and merge |
| [onnxruntime](https://github.com/microsoft/onnxruntime) | [22083](https://github.com/microsoft/onnxruntime/issues/22083) | [21897](https://github.com/microsoft/onnxruntime/pull/21897) | PR in progress |
| [pytorch](https://github.com/pytorch/pytorch) | [135919](https://github.com/pytorch/pytorch/issues/135919) | [136476](https://github.com/pytorch/pytorch/pull/136476) | Validated |
| [tensorflow-onnx](https://github.com/onnx/tensorflow-onnx) | [2358](https://github.com/onnx/tensorflow-onnx/issues/2358) | | Filed |
| [tensorrt](https://github.com/onnx/onnx-tensorrt) | [996](https://github.com/onnx/onnx-tensorrt/issues/996) | | Filed |
| [sklearn-onnx](https://github.com/onnx/sklearn-onnx) | [1126](https://github.com/onnx/sklearn-onnx/issues/1126) | [1130](https://github.com/onnx/sklearn-onnx/pull/1130) | Validated |
| [onnxconverter-common](https://github.com/microsoft/onnxconverter-common) | [302](https://github.com/microsoft/onnxconverter-common/issues/302) | | Filed |
| [onnxmltools](https://github.com/onnx/onnxmltools) | [700](https://github.com/onnx/onnxmltools/issues/700) | | Filed |
| [quantco/spox](https://github.com/Quantco/spox) | [179](https://github.com/Quantco/spox/issues/179) | | Validated |
| [onnx-feedstock](https://github.com/conda-forge/onnx-feedstock) | TBA | TBA | TBA |

# Contributors
Thanks to these individuals for their contributions in this release since last 1.17.0 release:
[Aditya Goel](https://github.com/adityagoel4512 "adityagoel4512"), [Adrian Lizarraga](https://github.com/adrianlizarraga "adrianlizarraga"), [Aman K. Shihab](https://github.com/amankshihab "amankshihab"), [Andreas Fehlner](https://github.com/andife "andife"), [Charles Volzka](https://github.com/cjvolzka "cjvolzka"), [Christian Bourjau](https://github.com/cbourjau "cbourjau"), [Danni](https://github.com/isdanni "isdanni"), [G. Ramalingam](https://github.com/gramalingam "gramalingam"), [Justin Chu](https://github.com/justinchuby "justinchuby"), [Kyle Sayers](https://github.com/kylesayrs "kylesayrs"), [Matthieu Darbois](https://github.com/mayeut "mayeut"), [Raghavan Naresh Sarangapani](https://github.com/roborags "roborags"), [Ramakrishnan Sivakumar](https://github.com/ramkrishna2910 "ramkrishna2910"), [RoboSchmied](https://github.com/RoboSchmied "RoboSchmied"), [Thiago Crepaldi](https://github.com/thiagocrepaldi "thiagocrepaldi"), [Xavier Dupré](https://github.com/xadupre "xadupre"), [ivberg](https://github.com/ivberg "ivberg"), [liqun Fu](https://github.com/liqunfu "liqunfu"), [sunflowersxu](https://github.com/sunflowersxu "sunflowersxu"), [uint256_t](https://github.com/maekawatoshiki "maekawatoshiki"), [yancong](https://github.com/ice-tong "ice-tong")

To get contributors: 
* Use [script](https://gist.github.com/abock/30fc4e8b1fd1e879e113597ff536aa35) written by [Aaron Bockover](https://github.com/abock).
* To generate an approximate list before the release branch is cut, use: `--git-branch main --since-latest-tag` instead.
    ```
    cd <ONNX_REPO_DIRECTORY>
    wget https://gist.github.com/abock/30fc4e8b1fd1e879e113597ff536aa35/raw/2b588790a5b8b2ba2bee047bc56fef8b2d378ae7/contributor-list.py
    GITHUB_TOKEN="YOUR_TOKEN" python contributor-list.py --github-repo-owner onnx --github-repo-name onnx --git-branch rel-1.17.0 --since-ref 
    v1.16.0
    ```
