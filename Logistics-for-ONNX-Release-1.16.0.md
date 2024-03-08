# ONNX Release 1.16.0

**Release Manager:** Charles Volzka

**Target Release date**: 03/18/2023

## Timetable (plan)

* 02/19 - Create [v1.16.0 release wiki](https://github.com/onnx/onnx/wiki/Logistics-for-ONNX-Release-1.16.0) with release schedule. (done)
* 02/20 - merge https://github.com/onnx/onnx/pull/5959 (prepare for rel-1.16.0) (in progress)
* 02/23 - Document key v1.16.0 changes for the release in this wiki. (done)
* 02/26 - Cut the release branch named `rel-1.16.0` from `main`
    * All PRs with [1.16 milestone](https://github.com/onnx/onnx/pulls?q=is%3Apr+is%3Aopen+milestone%3A1.16) must be validated and merged by this date.
    * Only bug / regression fixes allowed in `rel-1.16.0` after branch cut
    * 02/26 - create a pr to set VERSION_NUMBER content: 1.16.0rc1 and merge to `rel-1.16.0` branch
    * 02/26 - create a pr to bump VERSION_NUMBER to 1.17.0 in `main` branch
        * opset version will be bumped up once new/updated ops are added.
* 02/27 - Create test packages for v1.16.0rc1
* 03/06 - Create test packages for v1.16.0rc2
* Once validation is completed: (dates tentative based validation completion)
    * 03/15 - create a pr to set VERSION_NUMBER content: 1.16.0 and merge to `rel-1.16.0` branch
    * 03/18 - 1.16.0 Official Release

### References
* [Drafting ONNX Releases](https://github.com/onnx/onnx/blob/master/docs/OnnxReleases.md)

## Changelog

### Key Updates

* ai.onnx Opset 21
    * Update to support int4 and uint4:
        * [Cast](https://onnx.ai/onnx/operators/onnx__Cast.html#cast-21), [CastLike](https://onnx.ai/onnx/operators/onnx__CastLike.html#CastLike-21), [Constant](https://onnx.ai/onnx/operators/onnx__Constant.html#Constant-21), [ConstantOfShape](https://onnx.ai/onnx/operators/onnx__ConstantOfShape.html#ConstantOfShape-21), [Identity](https://onnx.ai/onnx/operators/onnx__Identity.html#Identity-21), [If](https://onnx.ai/onnx/operators/onnx__If.html#If-21), [Loop](https://onnx.ai/onnx/operators/onnx__Loop.html#Loop-21), [Reshape](https://onnx.ai/onnx/operators/onnx__Reshape.html#Reshape-21), [Scan](https://onnx.ai/onnx/operators/onnx__Scan.html#Scan-21), [Shape](https://onnx.ai/onnx/operators/onnx__Shape.html#Shape-21), [Size](https://onnx.ai/onnx/operators/onnx__Size.html#Size-21)
     * Update to support float8e4m3fnuz, float8e5m2, float8e5m2fnuz, int4 and uint4:
        * [Flatten](https://onnx.ai/onnx/operators/onnx__Flatten.html#Flatten-21), [Pad](https://onnx.ai/onnx/operators/onnx__Pad.html#Pad-21), [Squeeze](https://onnx.ai/onnx/operators/onnx__Squeeze.html#Squeeze-21), [Transpose](https://onnx.ai/onnx/operators/onnx__Transpose.html#Transpose-21), [Unsqueeze](https://onnx.ai/onnx/operators/onnx__Unsqueeze.html#Unsqueeze-21)
    * Support blocked quantization. Support int4, uint4, int16, and uint16:
        * [DequantizeLinear](https://onnx.ai/onnx/operators/onnx__DequantizeLinear.html#DequantizeLinear-21), [QuantizeLinear](https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html#QuantizeLinear-21),
    * Support bfloat16 and float16 scales. Support float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz quantized tensors:
        * [QLinearMatMul](https://onnx.ai/onnx/operators/onnx__QLinearMatMul.html#QLinearMatMul-21), 
    * Add `stash_type` attribute to [GroupNormalization](https://onnx.ai/onnx/operators/onnx__GroupNormalization.html#GroupNormalization-21)
* ai.onnx.ml Opset 5
    * Addeded new  operator [TreeEnsemble](https://onnx.ai/onnx/operators/onnx_aionnxml_TreeEnsemble.html#treeensemble-5-ai-onnx-ml)
    * Deprecated [TreeEnsembleClassifier](https://onnx.ai/onnx/operators/onnx_aionnxml_TreeEnsembleClassifier.html#l-onnx-opai-onnx-ml-treeensembleclassifier-5) and [TreeEnsembleRegressor](https://onnx.ai/onnx/operators/onnx_aionnxml_TreeEnsembleRegressor.html#l-onnx-opai-onnx-ml-treeensembleregressor-5)
* IR Version 10
    * Enabled UINT4, INT4 support
* Support Python 3.12



### New operators introduced in ai.onnx opset 21
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Operator updates in ai.onnx opset 21
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| Cast | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| CastLike | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Constant | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| ConstantOfShape | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| DequantizeLinear | Support blocked quantization. Support int4, uint4, int16, and uint16. ||[#5812](https://github.com/onnx/onnx/pull/5812) [#5811](https://github.com/onnx/onnx/pull/5811) [#5737](https://github.com/onnx/onnx/pull/5737) |:
| Identity | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| If | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Loop | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Pad | Support float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz, int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| QLinearMatMul | Support bfloat16 and float16 scales. Support float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz quantized tensors. ||[#5473](https://github.com/onnx/onnx/pull/5473)|:
| QuantizeLinear | Support blocked quantization. Support int4, uint4, int16, and uint16. ||[#5812](https://github.com/onnx/onnx/pull/5812) [#5811](https://github.com/onnx/onnx/pull/5811)|:
| Reshape | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Scan | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Shape | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Size | Support int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Squeeze | Support float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz, int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Transpose | Support float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz, int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| Unsqueeze | Support float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz, int4 and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:

### Function updates in ai.onnx opset 21
| Function Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| Flatten | float8e4m3fn, float8e4m3fnuz, float8e5m2, float8e5m2fnuz, int4, and uint4. ||[#5811](https://github.com/onnx/onnx/pull/5811)|:
| GroupNormalization | Add `stash_type` attribute ||[#5808](https://github.com/onnx/onnx/pull/5808)|:

### New operators introduced in ai.onnx.ml opset 5
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| TreeEnsemble | Returns the regressed values for each input in a batch. Replaces deprecated TreeEnsembleClassifier and TreeEnsembleRegressor ||[#5874](https://github.com/onnx/onnx/pull/5874)|

### Operator updates in ai.onnx.ml opset 5
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
| TreeEnsembleClassifier | DEPRECATED - Use [TreeEnsemble](https://onnx.ai/onnx/operators/onnx_aionnxml_TreeEnsemble.html#l-onnx-docai-onnx-ml-treeensemble) instead ||[#5874](https://github.com/onnx/onnx/pull/5874)|:
| TreeEnsembleRegressor | DEPRECATED - Use [TreeEnsemble](https://onnx.ai/onnx/operators/onnx_aionnxml_TreeEnsemble.html#l-onnx-docai-onnx-ml-treeensemble) instead ||[#5874](https://github.com/onnx/onnx/pull/5874)|:

### Bugfixes and infrastructure improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Enable empty list of values as attribute (#5559) | [5559](https://github.com/onnx/onnx/pull/5559) | |
| Add backward conversions from 18->17 for reduce ops (#5606) | [5606](https://github.com/onnx/onnx/pull/5606) | |
| DFT-20 version converter (#5613) | [5613](https://github.com/onnx/onnx/pull/5613) | |
| Fix version-converter to generate valid identifiers (#5628) | [5628](https://github.com/onnx/onnx/pull/5628) | |
| Reserve removed proto fields (#5643) | [5643](https://github.com/onnx/onnx/pull/5643) | |
| Cleanup shape inference implementation (#5596) | [5596](https://github.com/onnx/onnx/pull/5596) | |
| Do not use LFS64 on non-glibc linux (#5669) | [5668](https://github.com/onnx/onnx/pull/5669) | |
| Drop "one of" default attribute check in LabelEncoder (#5673) | [5673](https://github.com/onnx/onnx/pull/5673) | |
| TreeEnsemble base values for the reference implementation (#5665) | [5665](https://github.com/onnx/onnx/pull/5665) | |
| Parser/printer support external data format (#5688) | [5688](https://github.com/onnx/onnx/pull/5688) | |
| [cmake] Place export target file in the correct directory (#5677) | [5677](https://github.com/onnx/onnx/pull/5677) | |
| Bump CMAKE_CXX_STANDARD as 17 globally (#5612) | [5612](https://github.com/onnx/onnx/pull/5612) | |
| Fix shape inference for DequantizeLinear (#5709) | [5709](https://github.com/onnx/onnx/pull/5709) | |
| Fix swapped version numbers in version converter (#5734) | [5734](https://github.com/onnx/onnx/pull/5734) | |
| Expose LexicalScopeContext in checker.py (#5693) | [5693](https://github.com/onnx/onnx/pull/5693) | |
| Create in-memory large models without serializing large initializers through protobuf (#5685) | [5685](https://github.com/onnx/onnx/pull/5685) | |
| Define `__all__` in onnx.reference (#5749) | [5749](https://github.com/onnx/onnx/pull/5749) | |
| Add default for check_function & Use lexical_scope_ctx for readability (#5757) | [5757](https://github.com/onnx/onnx/pull/5757) | |
| Make ReferenceEvaluator support ModelContainer (#5754) | [5754](https://github.com/onnx/onnx/pull/5754) | |
| Fix reference implementation for loops with optional number of iterations (#5752) | [5752](https://github.com/onnx/onnx/pull/5752) | |
| Print the actual and expected attribute types in checker (#5762) | [5762](https://github.com/onnx/onnx/pull/5762) | |
| Resurrect check function context logic (#5778) | [5778](https://github.com/onnx/onnx/pull/5778) | |
| Include pyi files in build (#5777) | [5777](https://github.com/onnx/onnx/pull/5777) | |
| Fix conversion to zero for E4M3FNUZ and E5M2FNUZ (#5764) | [5764](https://github.com/onnx/onnx/pull/5764) | |
| Support Unicode file paths when loading an ONNX file (#5806) | [5806](https://github.com/onnx/onnx/pull/5806) | |
| Removed unused string_view include (#5813) | [5813](https://github.com/onnx/onnx/pull/5813) | |
| Use mac-release 10.15 (#5820) | [5820](https://github.com/onnx/onnx/pull/5820) | |
| fix: need setuptools>=64 for editable_mode (#5827) | [5827](https://github.com/onnx/onnx/pull/5827) | |
| Process subgraphs in inliner (#5841) | [5841](https://github.com/onnx/onnx/pull/5841) | |
| Enable unity(Jumbo) builds (#5768) | [5768](https://github.com/onnx/onnx/pull/5768) | |
| Print tensor dtypes as strings in shape inference (#5856) | [5856](https://github.com/onnx/onnx/pull/5856) | |
| Bump up IR_VERSION to 10 (#5860) | [5860](https://github.com/onnx/onnx/pull/5860) | |
| Support Python 3.12 (#5743) | [5743](https://github.com/onnx/onnx/pull/5743) | |
| Fix corner case where output size need to reduce by one in MaxPool (#5741) | [5741](https://github.com/onnx/onnx/pull/5741) | |
| Bump Numpy minimal version to 1.20 (#5902) | [5902](https://github.com/onnx/onnx/pull/5902) | |
| Fix endianness conversion in numpy_helper.to_array() (#5904) | [5904](https://github.com/onnx/onnx/pull/5904) | |
| Add valueinfos field to FunctionProto (#5903) | [5903](https://github.com/onnx/onnx/pull/5903) | |
| Remove deprecated properties from FormalParameter (#5921) | [5921](https://github.com/onnx/onnx/pull/5921) | |
| Add proto support for overloaded functions (#5011) | [5011](https://github.com/onnx/onnx/pull/5011) | |
| Add parser support for int4 types (#5934) | [5934](https://github.com/onnx/onnx/pull/5934) | |
| Update proto to add metadata props (#5938) | [5938](https://github.com/onnx/onnx/pull/5938) | |
| The latest Cmake 3.28.3 is failing with "Could NOT find Protobuf (missing: Protobuf_LIBRARIES)". Use Cmake 3.27.9 (#5951) | [5951](https://github.com/onnx/onnx/pull/5951) | |
| Fix ReferenceEvaluator when run from a subclass (#5936) | [5936](https://github.com/onnx/onnx/pull/5936) | |


### Test improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Set tolerance for dft tests (#5623) | [5623](https://github.com/onnx/onnx/pull/5623) | |
| Delete onnx/test/reference_evaluator_backend_test.py (#5667) | [5667](https://github.com/onnx/onnx/pull/5667) | |
| Update reducesum test name - test name was duplicated (#5664) | [5664](https://github.com/onnx/onnx/pull/5664) | |
| Remove global counters in tests (#5661) | [5661](https://github.com/onnx/onnx/pull/5661) | |
| Add missing ReduceMax's empty set test (#5684) | [5684](https://github.com/onnx/onnx/pull/5684) | |
| Skip ssd_mobilenet_v1 due to subgraph shape inference enhancement (#5700) | [5700](https://github.com/onnx/onnx/pull/5700) | |
| Clean up backend tests for ONNX Runtime (#5814) | [5814](https://github.com/onnx/onnx/pull/5814) | |
| Skip some int4 test with old numpy version (#5858) | [5858](https://github.com/onnx/onnx/pull/5858) | |


### CI improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Fix Windows weekly release CI failure (#5621) | [5621](https://github.com/onnx/onnx/pull/5621) | |
| Catch untracked files by node test generation in CI (#5615) | [5615](https://github.com/onnx/onnx/pull/5615) | |
| Bump types-protobuf from 4.24.0.1 to 4.24.0.2 (#5631) | [5631](https://github.com/onnx/onnx/pull/5631) | |
| Bump clang-format from 16.0.6 to 17.0.1 (#5632) | [5632](https://github.com/onnx/onnx/pull/5632) | |
| Bump black from 23.7.0 to 23.9.1 (#5633) | [5633](https://github.com/onnx/onnx/pull/5633) | |
| Bump ruff from 0.0.289 to 0.0.291 (#5634) | [5634](https://github.com/onnx/onnx/pull/5634) | |
| Bump docker/setup-qemu-action from 2.2.0 to 3.0.0 (#5635) | [5635](https://github.com/onnx/onnx/pull/5635) | |
| Bump reviewdog/action-shellcheck from 1.18.1 to 1.19.0 (#5636) | [5636](https://github.com/onnx/onnx/pull/5636) | |
| Bump ZedThree/clang-tidy-review from 0.13.3 to 0.13.4 (#5637) | [5637](https://github.com/onnx/onnx/pull/5637) | |
| Bump reviewdog/action-cpplint from 1.0.0 to 1.1.0 (#5638) | [5638](https://github.com/onnx/onnx/pull/5638) | |
| Bump actions/upload-artifact from 3.1.2 to 3.1.3 (#5639) | [5639](https://github.com/onnx/onnx/pull/5639) | |
| Bump actions/checkout from 3.6.0 to 4.1.0 (#5640) | [5640](https://github.com/onnx/onnx/pull/5640) | |
| Bump reviewdog/action-misspell from 1.13.1 to 1.14.0 (#5641) | [5641](https://github.com/onnx/onnx/pull/5641) | |
| Disable non-const reference check from cpplint (#5627) | [5627](https://github.com/onnx/onnx/pull/5627) | |
| Report coverage to codecov (#5660) | [5660](https://github.com/onnx/onnx/pull/5660) | |
| Fix Windows Release CI failure due to unresolved external symbol (#5678) | [5678](https://github.com/onnx/onnx/pull/5678) | |
| Update package-data to include pyi files (#5697) | [5697](https://github.com/onnx/onnx/pull/5697) | |
| Fix std::tolower missing compile error in cl.exe (#5714) | [5714](https://github.com/onnx/onnx/pull/5714) | |
| Bump ruff from 0.0.291 to 0.1.3 (#5723) | [5723](https://github.com/onnx/onnx/pull/5723) | |
| Bump mypy from 1.5.1 to 1.6.1 (#5724) | [5724](https://github.com/onnx/onnx/pull/5724) | |
| Bump clang-format from 17.0.1 to 17.0.3 (#5725) | [5725](https://github.com/onnx/onnx/pull/5725) | |
| Bump ossf/scorecard-action from 2.2.0 to 2.3.1 (#5733) | [5733](https://github.com/onnx/onnx/pull/5733) | |
| Bump actions/checkout from 4.1.0 to 4.1.1 (#5732) | [5732](https://github.com/onnx/onnx/pull/5732) | |
| Bump ZedThree/clang-tidy-review from 0.13.4 to 0.14.0 (#5731) | [5731](https://github.com/onnx/onnx/pull/5731) | |
| Bump actions/setup-python from 4.7.0 to 4.7.1 (#5729) | [5729](https://github.com/onnx/onnx/pull/5729) | |
| Bump black from 23.9.1 to 23.10.1 (#5728) | [5728](https://github.com/onnx/onnx/pull/5728) | |
| Bump editorconfig-checker from 2.7.2 to 2.7.3 (#5726) | [5726](https://github.com/onnx/onnx/pull/5726) | |
| Bump stefanzweifel/git-auto-commit-action from 4.16.0 to 5.0.0 (#5730) | [5730](https://github.com/onnx/onnx/pull/5730) | |
| Bump types-protobuf from 4.24.0.2 to 4.24.0.4 (#5727) | [5727](https://github.com/onnx/onnx/pull/5727) | |
| Enable flake8-builtins rules (#5706) | [5706](https://github.com/onnx/onnx/pull/5706) | |
| Bump actions/deploy-pages from 2.0.4 to 2.0.5 (#5785) | [5785](https://github.com/onnx/onnx/pull/5785) | |
| Bump ruff from 0.1.3 to 0.1.6 (#5786) | [5786](https://github.com/onnx/onnx/pull/5786) | |
| Bump black from 23.10.1 to 23.11.0 (#5787) | [5787](https://github.com/onnx/onnx/pull/5787) | |
| Bump mypy from 1.6.1 to 1.7.1 (#5789) | [5789](https://github.com/onnx/onnx/pull/5789) | |
| Bump clang-format from 17.0.3 to 17.0.6 (#5788) | [5788](https://github.com/onnx/onnx/pull/5788) | |
| Use find_package() to locate googletest and benchmark dependencies (#5804) | [5804](https://github.com/onnx/onnx/pull/5804) | |
| Bump actions/deploy-pages from 2.0.5 to 4.0.2 (#5835) | [5835](https://github.com/onnx/onnx/pull/5835) | |
| Bump actions/upload-pages-artifact from 2.0.0 to 3.0.0 (#5831) | [5831](https://github.com/onnx/onnx/pull/5831) | |
| Bump actions/stale from 8.0.0 to 9.0.0 (#5832) | [5832](https://github.com/onnx/onnx/pull/5832) | |
| Bump mypy from 1.7.1 to 1.8.0 (#5839) | [5839](https://github.com/onnx/onnx/pull/5839) | |
| Bump actions/configure-pages from 3.0.6 to 4.0.0 (#5833) | [5833](https://github.com/onnx/onnx/pull/5833) | |
| Bump actions/setup-python from 4.7.1 to 5.0.0 (#5829) | [5829](https://github.com/onnx/onnx/pull/5829) | |
| Bump ruff from 0.1.6 to 0.1.9 (#5836) | [5836](https://github.com/onnx/onnx/pull/5836) | |
| Bump reviewdog/action-misspell from 1.14.0 to 1.15.0 (#5834) | [5834](https://github.com/onnx/onnx/pull/5834) | |
| Bump black from 23.11.0 to 23.12.1 (#5837) | [5837](https://github.com/onnx/onnx/pull/5837) | |
| Bump isort from 5.12.0 to 5.13.2 (#5838) | [5838](https://github.com/onnx/onnx/pull/5838) | |
| Bump actions/upload-artifact from 3.1.3 to 4.0.0 (#5830) | [5830](https://github.com/onnx/onnx/pull/5830) | |
| Revert "Bump actions/upload-artifact from 3.1.3 to 4.0.0" (#5845) | [5845](https://github.com/onnx/onnx/pull/5845) | |
| unblock ci by skipping known ort test failures (#5896) | [5896](https://github.com/onnx/onnx/pull/5896) | |
| Bump microsoft/setup-msbuild from 1.3.1 to 2.0.0 (#5892) | [5892](https://github.com/onnx/onnx/pull/5892) | |
| Bump ruff from 0.1.9 to 0.2.1 (#5888) | [5888](https://github.com/onnx/onnx/pull/5888) | |
| Add License/Copyright headers to azure yml files (#5923) | [5923](https://github.com/onnx/onnx/pull/5923) | |


### Documentation updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Updated docs for DynamicQuantizeLinear to be consistent with reference implementation (#5603) | [5603](https://github.com/onnx/onnx/pull/5603) | |
| Clarify `cond` to `If` must contain a single element (#5617) | [5617](https://github.com/onnx/onnx/pull/5617) | |
| Update README.md (#5630) | [5630](https://github.com/onnx/onnx/pull/5630) | |
| Fix affineGrid doc error - output shape shall has no 'C' in it (#5648) | [5648](https://github.com/onnx/onnx/pull/5648) | |
| Use absolute link in README.md entirely (#5663) | [5663](https://github.com/onnx/onnx/pull/5663) | |
| Reference implementation for TfIdfVectorizer supports string inputs (#5650) | [5650](https://github.com/onnx/onnx/pull/5650) | |
| [Doc clarification] Added unidirectional text for LayerNorm (#5686) | [5686](https://github.com/onnx/onnx/pull/5686) | |
| Add documentation for inliner (#5712) | [5712](https://github.com/onnx/onnx/pull/5712) | |
| update release doc for tag creation (#5721) | [5721](https://github.com/onnx/onnx/pull/5721) | |
| bump up VERSION_NUMBER to 1.16.0 (#5722) | [5722](https://github.com/onnx/onnx/pull/5722) | |
| Doc: Add exception checks in check_model (#5736) | [5736](https://github.com/onnx/onnx/pull/5736) | |
| Use docconvert to normalize docstring to Google style (#5580) | [5580](https://github.com/onnx/onnx/pull/5580) | |
| Update diff2html to support dark theme when showing operator differences (#5795) | [5795](https://github.com/onnx/onnx/pull/5795) | |
| Replace sanity with saftey for inclusive terminology (#5802) | [5802](https://github.com/onnx/onnx/pull/5802) | |
| Fix reference implementation for nested local functions (#5817) | [5817](https://github.com/onnx/onnx/pull/5817) | |
| Fix documentation in file *.proto about FLOAT8E5M2FNUZ (#5849) | [5849](https://github.com/onnx/onnx/pull/5849) | |
| Increment year to 2024 in conf.py (#5855) | [5855](https://github.com/onnx/onnx/pull/5855) | |
| Add `perm` length constraint in Transpose doc (#5857) | [5857](https://github.com/onnx/onnx/pull/5857) | |
| Update sc-election-guidelines (Remove non existing Campaigning session) (#5797) | [5797](https://github.com/onnx/onnx/pull/5797) | |
| Improve attribute docs formatting on the docs site (#5873) | [5873](https://github.com/onnx/onnx/pull/5873) | |
| Fix label encoder definition in schema (#5863) | [5863](https://github.com/onnx/onnx/pull/5863) | |
| Add badges to the README (#5928) | [5928](https://github.com/onnx/onnx/pull/5928) | |
| Document UINT4, INT4 storage type (#5933) | [5933](https://github.com/onnx/onnx/pull/5933) | |
| Update batchnorm documentation (number of outputs for training mode) (#5932) | [5932](https://github.com/onnx/onnx/pull/5932) | |
| Q/DQ docs readability + 4bit info in onnx.proto (#5937) | [5937](https://github.com/onnx/onnx/pull/5937) | |


### Security updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Fix path sanitization bypass leading to arbitrary read | [#5917](https://github.com/onnx/onnx/pull/5917) | | |
| Fix Out of bounds read due to lack of string termination in assert (#5918) | [5918](https://github.com/onnx/onnx/pull/5918) | | |


### Deprecation notice
* TreeEnsembleClassifier and TreeEnsembleRegressor ai.onnx.ml operators have been deprecated. 
    * Use [TreeEnsemble](https://onnx.ai/onnx/operators/onnx_aionnxml_TreeEnsemble.html#l-onnx-docai-onnx-ml-treeensemble) instead.
* Remove FormalParameter properties that were depreciated in ONNX 1.14 by [5074](https://github.com/onnx/onnx/issues/5074)

### Partner validation requests
* [onnxruntime](issue to be created when rc is available https://github.com/microsoft/onnxruntime)
* [pytorch](https://github.com/pytorch/pytorch) validated ([https://github.com/pytorch/pytorch/pull/110663](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fpytorch%2Fpytorch%2Fpull%2F110663&data=05%7C01%7CLiqun.Fu%40microsoft.com%7Cb727256d33b84ada77f908dbca92505d%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C638326502011167797%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=4I%2Fnfov7VfA%2Bak1UWJuBArfxC18tTAAMk9lYeR%2FRdik%3D&reserved=0))
* [onnx-tensorflow](https://github.com/onnx/onnx-tensorflow/issues) https://github.com/onnx/onnx-tensorflow/issues/1068
* [tensorflow-onnx](https://github.com/onnx/tensorflow-onnx/issues) https://github.com/onnx/tensorflow-onnx/issues/2254
* [sklearn-onnx](https://github.com/onnx/sklearn-onnx/issues) https://github.com/onnx/sklearn-onnx/issues/1033
* [onnxmltools](https://github.com/onnx/onnxmltools/issues) https://github.com/onnx/onnxmltools/issues/659
* [onnx-tensort](https://github.com/onnx/onnx-tensorrt/issues) https://github.com/onnx/onnx-tensorrt/issues/942
* [onnx-coreml](https://github.com/onnx/onnx-coreml/issues) this repo is archieved

# Contributors
To get contributors: 
* Use [script](https://gist.github.com/abock/30fc4e8b1fd1e879e113597ff536aa35) written by [Aaron Bockover](https://github.com/abock).
* To generate an approximate list before the release branch is cut, use: `--git-branch main --since-latest-tag` instead.
    ```
    cd <ONNX_REPO_DIRECTORY>
    wget https://gist.github.com/abock/30fc4e8b1fd1e879e113597ff536aa35/raw/2b588790a5b8b2ba2bee047bc56fef8b2d378ae7/contributor-list.py
    GITHUB_TOKEN="YOUR_TOKEN" python contributor-list.py --github-repo-owner onnx --github-repo-name onnx --git-branch rel-1.16.0 --since-ref 
    v1.15.0
    ```

Thanks to these individuals for their contributions in this release since last 1.15.0 release:

[Aditya Goel](https://github.com/adityagoel4512 "adityagoel4512"), [Adrian Lizarraga](https://github.com/adrianlizarraga "adrianlizarraga"), [Andreas Fehlner](https://github.com/andife "andife"), [Charles Volzka](https://github.com/cjvolzka "cjvolzka"), [Daniel Richard G](https://github.com/iskunk "iskunk"), [Danni](https://github.com/isdanni "isdanni"), [G. Ramalingam](https://github.com/gramalingam "gramalingam"), [Gal Hubara-Agam](https://github.com/galagam "galagam"), [Ilya Lavrenov](https://github.com/ilya-lavrenov "ilya-lavrenov"), [Justin Chu](https://github.com/justinchuby "justinchuby"), [Tabari Alexander](https://github.com/tehbone "tehbone"), [Takeshi Watanabe](https://github.com/take-cheeze "take-cheeze"), [WORLD PEACE](https://github.com/captainIT "captainIT"), [Wouter Deconinck](https://github.com/wdconinc "wdconinc"), [Xavier Dupré](https://github.com/xadupre "xadupre"), [Yuan Yao](https://github.com/yuanyao-nv "yuanyao-nv"), [dependabot[bot]](https://github.com/dependabot%5Bbot%5D "dependabot[bot]"), [galagam](https://github.com/galagam "galagam"), [jslap-ubi](https://github.com/jslap-ubi "jslap-ubi"), [liqun Fu](https://github.com/liqunfu "liqunfu")

