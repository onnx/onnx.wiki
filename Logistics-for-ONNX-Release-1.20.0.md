# ONNX Release 1.20.0

**Release Manager:** Ti-Tai Wang (Microsoft)

## Timetable (plan)

* 10/14 - Create v1.20.0 release wiki
* 10/30 - Cut the release branch named `rel-1.20.0` from `main`
* 10/30 - Document key v1.20.0 changes for the release in this wiki
* 11/06 - 1.20.0rc1 is at https://pypi.org/project/onnx/
* 11/06 - Issues at partner repos
* 11/25 - 1.20.0rc2 is at https://pypi.org/project/onnx/
* 12/1 - Validation completion target for v1.20.0. 



## Updated Op list:

[Cast](https://onnx.ai/onnx/operators/onnx__Cast.html#cast-25), [CastLike](https://onnx.ai/onnx/operators/onnx__CastLike.html#castlike-25), [Constant](https://onnx.ai/onnx/operators/onnx__Constant.html#constant-25), [ConstantOfShape](https://onnx.ai/onnx/operators/onnx__ConstantOfShape.html#constantofshape-25), [DequantizeLinear](https://onnx.ai/onnx/operators/onnx__DequantizeLinear.html#dequantizelinear-25), [Flatten](https://onnx.ai/onnx/operators/onnx__Flatten.html#flatten-25), [Identity](https://onnx.ai/onnx/operators/onnx__Identity.html#identity-25), [If](https://onnx.ai/onnx/operators/onnx__If.html#if-25), [Loop](https://onnx.ai/onnx/operators/onnx__Loop.html#loop-25), [Pad](https://onnx.ai/onnx/operators/onnx__Pad.html#pad-25), [QuantizeLinear](https://onnx.ai/onnx/operators/onnx__QuantizeLinear.html#quantizelinear-25), [Reshape](https://onnx.ai/onnx/operators/onnx__Reshape.html#reshape-25), [Scan](https://onnx.ai/onnx/operators/onnx__Scan.html#scan-25), [Shape](https://onnx.ai/onnx/operators/onnx__Shape.html#shape-25), [Size](https://onnx.ai/onnx/operators/onnx__Size.html#size-25), [Squeeze](https://onnx.ai/onnx/operators/onnx__Squeeze.html#squeeze-25), [Transpose](https://onnx.ai/onnx/operators/onnx__Transpose.html#transpose-25), [Unsqueeze](https://onnx.ai/onnx/operators/onnx__Unsqueeze.html#unsqueeze-25)

## Key Updates:

### Breaking Changes and Deprecations
* Update manylinux_2014 -> manylinux_2_28 ([#7151](https://github.com/onnx/onnx/pull/7151))
* Update attention gqa to use repeat interleave within repeat kv ([#7274](https://github.com/onnx/onnx/pull/7274))
* Update required Python version to 3.10 and related fixes ([#7220](https://github.com/onnx/onnx/pull/7220))
* Remove Python 3.9 wheel build ([#7217](https://github.com/onnx/onnx/pull/7217))
* Remove deprecated methods ([#7214](https://github.com/onnx/onnx/pull/7214))

### Spec and Operator
* Add 2 bit support to onnx ([#7446](https://github.com/onnx/onnx/pull/7446))
* Remove enforcement to node determinism attribute ([#7473](https://github.com/onnx/onnx/pull/7473))
* Fix handling of empty inputs for the Softmax operator ([#7206](https://github.com/onnx/onnx/pull/7206))
* Fix OneHotEncoder segfault due to missing input shape validation ([#7302](https://github.com/onnx/onnx/pull/7302))
* Fix Attention backend test: correct dimension of Range input ([#7300](https://github.com/onnx/onnx/pull/7300))
* Fix Range input rank in Attention op function definition ([#7240](https://github.com/onnx/onnx/pull/7240))
* Update Reduce op doc for empty axes ([#7421](https://github.com/onnx/onnx/pull/7421))
* Add additional test cases for MatMul operator ([#7407](https://github.com/onnx/onnx/pull/7407))
* Fix ScatterND spec ([#7406](https://github.com/onnx/onnx/pull/7406))
* Add node determinism attribute to operator schemas ([#7176](https://github.com/onnx/onnx/pull/7176))

### Reference Implementation
* Fix division for integer dtype in reference implementation ([#7203](https://github.com/onnx/onnx/pull/7203))
* Fix noop_with_empty_axes in Reduce ops ([#7394](https://github.com/onnx/onnx/pull/7394))
* Fix warnings in testing ([#7367](https://github.com/onnx/onnx/pull/7367))
* Throw TypeError for invalid input types ([#7366](https://github.com/onnx/onnx/pull/7366))
* Rename variables in RotaryEmbedding reference for clarity ([#7316](https://github.com/onnx/onnx/pull/7316))
* Reference evaluator: treat empty axes as empty ([#7244](https://github.com/onnx/onnx/pull/7244))
* Clean up reference evaluator tests ([#7238](https://github.com/onnx/onnx/pull/7238))

### Utilities and Tools
* Fix `IsOnnxStaticRegistrationDisabled()` inline function breaking schema registration in external modules ([#7409](https://github.com/onnx/onnx/pull/7409))
* Allow conversion from `OpSchema` to `OpSchemaRegisterOnce` ([#7390](https://github.com/onnx/onnx/pull/7390))
* Disable nanobind leak warnings in `cpp2py_export` ([#7334](https://github.com/onnx/onnx/pull/7334))
* Add additional 19 → 18 conversion supports ([#7422](https://github.com/onnx/onnx/pull/7422))
* Create 19 → 18 type op conversion ([#7319](https://github.com/onnx/onnx/pull/7319))
* Clean up shape inference imports ([#7278](https://github.com/onnx/onnx/pull/7278))


### Build, CI and Tests
* Create `CPPLINT.cfg` ([#7198](https://github.com/onnx/onnx/pull/7198))
* Lift minimum Protobuf version for Python 3.14+ on macOS ([#7419](https://github.com/onnx/onnx/pull/7419))
* Downgrade `reuse.yml` ([#7395](https://github.com/onnx/onnx/pull/7395))
* Add CMake test ([#7387](https://github.com/onnx/onnx/pull/7387))
* Fix a syntactic error in `ONNXConfig.cmake.in` ([#7385](https://github.com/onnx/onnx/pull/7385))
* Enable Python 3.14 in main ([#7384](https://github.com/onnx/onnx/pull/7384))
* Update manylinux image in `release_linux.yml` ([#7383](https://github.com/onnx/onnx/pull/7383))
* Support Ninja builds ([#7332](https://github.com/onnx/onnx/pull/7332))
* Update `pixi.lock` file ([#7331](https://github.com/onnx/onnx/pull/7331))
* Fix CMake expression for `find_package` ([#7295](https://github.com/onnx/onnx/pull/7295))
* General CMake fixes ([#7291](https://github.com/onnx/onnx/pull/7291))
* Remove `ml_dtypes` from `requirements-dev.txt` ([#7290](https://github.com/onnx/onnx/pull/7290))
* Fix conditional for downloading artifacts in mac workflow ([#7413](https://github.com/onnx/onnx/pull/7413))
* Update `release_mac.yml`: change `3.14-dev` to `3.14` ([#7396](https://github.com/onnx/onnx/pull/7396))
* Update `release_mac.yml`: skip pytest for `3.14-dev` ([#7369](https://github.com/onnx/onnx/pull/7369))
* Add GitHub Actions security analysis with Zizmor ([#7363](https://github.com/onnx/onnx/pull/7363))
* Enable macOS + Python 3.13 test ([#7330](https://github.com/onnx/onnx/pull/7330))
* Fix testsuite failures on s390x ([#7309](https://github.com/onnx/onnx/pull/7309))
* Improve `abi3audit` checks in `release_*.yml` ([#7293](https://github.com/onnx/onnx/pull/7293))
* Add `abi3audit` to `release_linux.yml` ([#7288](https://github.com/onnx/onnx/pull/7288))
* Update `pixi.{toml,lock}` and create issues if CI fails ([#7280](https://github.com/onnx/onnx/pull/7280))
* Replace pybind11 with nanobind for Python stable ABI support ([#7276](https://github.com/onnx/onnx/pull/7276))

### Documentation
* Add trademark information (`README.md`) ([#7189](https://github.com/onnx/onnx/pull/7189))
* Update `RELEASE-MANAGEMENT.md` ([#7188](https://github.com/onnx/onnx/pull/7188))
* Improve conditions in `create_release.yml` ([#7186](https://github.com/onnx/onnx/pull/7186))
* Improve release documentation (`OnnxReleases.md`) ([#7187](https://github.com/onnx/onnx/pull/7187))
* Improve `OnnxReleases.md` ([#7202](https://github.com/onnx/onnx/pull/7202))
* Add install command to `OnnxReleases.md` ([#7204](https://github.com/onnx/onnx/pull/7204))
* Add markdown file and diagram for in-place KV cache ([#7205](https://github.com/onnx/onnx/pull/7205))
* Bump versions for 1.20.0 ([#7436](https://github.com/onnx/onnx/pull/7436))
* Update IR VERSION 12 published date to August 26, 2025 ([#7431](https://github.com/onnx/onnx/pull/7431))
* Clean up pull request template comments ([#7415](https://github.com/onnx/onnx/pull/7415))
* Simplify upload instructions ([#7414](https://github.com/onnx/onnx/pull/7414))
* Add ONNX versions 1.16.1, 1.16.2, and 1.19.1 ([#7411](https://github.com/onnx/onnx/pull/7411))
* Update versioning information in `Versioning.md` ([#7410](https://github.com/onnx/onnx/pull/7410))
* Improve documentation formatting ([#7408](https://github.com/onnx/onnx/pull/7408))
* Update transpose documentation ([#7405](https://github.com/onnx/onnx/pull/7405))
* Add copyright and license information to `main.cc` ([#7397](https://github.com/onnx/onnx/pull/7397))
* Update `LAST_RELEASE_VERSION` to 1.19.1 (missed in last version) ([#7391](https://github.com/onnx/onnx/pull/7391))
* Explicitly specify the Google Python Style Guide in `CONTRIBUTING.md` ([#7381](https://github.com/onnx/onnx/pull/7381))
* Update `RELEASE-MANAGEMENT.md` ([#7380](https://github.com/onnx/onnx/pull/7380))
* Update `.editorconfig` check to include YAML and Markdown files ([#7370](https://github.com/onnx/onnx/pull/7370))
* Improve markdown files ([#7368](https://github.com/onnx/onnx/pull/7368))
* Update `data_location` docs to match `onnx.in.proto` ([#7347](https://github.com/onnx/onnx/pull/7347))
* Add `abi3` information to `README.md` ([#7289](https://github.com/onnx/onnx/pull/7289))
* Update `OnnxReleases.md` with correct pipeline configs ([#7252](https://github.com/onnx/onnx/pull/7252))
* Update figures and `RELEASE-MANAGEMENT.md` ([#7250](https://github.com/onnx/onnx/pull/7250))
* Update `RELEASE-MANAGEMENT.md` ([#7239](https://github.com/onnx/onnx/pull/7239))
* Add reproducible builds section to `README.md` ([#7237](https://github.com/onnx/onnx/pull/7237))
* Fix release condition in `create_release.yml` ([#7230](https://github.com/onnx/onnx/pull/7230))
* Update `RELEASE-MANAGEMENT.md` ([#7216](https://github.com/onnx/onnx/pull/7216))

## Partner Repo issues:
* onnxruntime: https://github.com/microsoft/onnxruntime/issues/26520
* PyTorch: https://github.com/pytorch/pytorch/issues/167284
* spox: https://github.com/Quantco/spox/issues/257
