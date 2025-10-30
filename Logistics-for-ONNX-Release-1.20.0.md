# ONNX Release 1.20.0

**Release Manager:** Ti-Tai Wang (Microsoft)

## Timetable (plan)

* 10/14 - Create v1.20.0 release wiki
* TBD - Cut the release branch named `rel-1.20.0` from `main`
* TBD - Document key v1.20.0 changes for the release in this wiki
* TBD - 1.20.0rc1 is at https://test.pypi.org/project/onnx/ (done)
* TBD - Issues at partner repos (done)
* TBD - 1.20.0rc2 is at https://test.pypi.org/project/onnx/ (done)
* TBD - Validation completion target for v1.20.0rc1. 



## Updated Op list:

> [!NOTE]
> There is no opset version update in v1.20.0

## Key Updates:

### Breaking Changes and Deprecations
* Update manylinux_2014 -> manylinux_2_28 ([#7151](https://github.com/onnx/onnx/pull/7151))
* Update attention gqa to use repeat interleave within repeat kv ([#7274](https://github.com/onnx/onnx/pull/7274))
* Update required Python version to 3.10 and related fixes ([#7220](https://github.com/onnx/onnx/pull/7220))
* Remove Python 3.9 wheel build ([#7217](https://github.com/onnx/onnx/pull/7217))
* Remove deprecated methods ([#7214](https://github.com/onnx/onnx/pull/7214))

### Spec and Operator
* bump version to 1.20.0, opset to 25 (#7197)
* fixed handling of empty inputs for the softmax operator (#7206)
* Fix OneHotEncoder segfault due to missing input shape validation ([](https://github.com/onnx/onnx/pull/7302))
* Last fix to attention backend test, fix dimension of Range input ([](https://github.com/onnx/onnx/pull/7300))
* Fix Range input rank in Attention op function definition ([](https://github.com/onnx/onnx/pull/7240))
* Update reduce op doc for empty axes ([](https://github.com/onnx/onnx/pull/7421))
* Additional test cases for MatMul operator ([](https://github.com/onnx/onnx/pull/7407))
* Fix ScatterND spec ([](https://github.com/onnx/onnx/pull/7406))
* fixed handling of empty inputs for the softmax operator ([](https://github.com/onnx/onnx/pull/7206))
* Add node determinism attribute to operator schemas ([](https://github.com/onnx/onnx/pull/7176))

### Reference Implementation
* Fix division for integer dtype in reference implementation ([#7203](https://github.com/onnx/onnx/pull/7203))
* Fix noop_with_empty_axes in reduce ops ([](https://github.com/onnx/onnx/pull/7394))
* Fix warnings in testing ([](https://github.com/onnx/onnx/pull/7367))
* Throw TypeError ([](https://github.com/onnx/onnx/pull/7366))
* Rename variables in rotary embedding reference for clarity ([](https://github.com/onnx/onnx/pull/7316))
* Reference evaluator: treat empty axes as empty ([](https://github.com/onnx/onnx/pull/7244))
* Clean up reference evaluator tests ([](https://github.com/onnx/onnx/pull/7238))
* Fix division for integer dtype in reference implementation ([](https://github.com/onnx/onnx/pull/7203))

### Utilities and Tools
* Fix IsOnnxStaticRegistrationDisabled() inline function breaking schema registration in external modules ([](https://github.com/onnx/onnx/pull/7409))
* Allow conversion from OpSchema to OpSchemaRegisterOnce ([](https://github.com/onnx/onnx/pull/7390))
* Disable nanobind leak warnings in cpp2py_export ([](https://github.com/onnx/onnx/pull/7334))
* More 19 to 18 conversion supports ([](https://github.com/onnx/onnx/pull/7422))
* Create 19 -> 18 type op conversion ([](https://github.com/onnx/onnx/pull/7319))
* Clean up shape inference imports ([](https://github.com/onnx/onnx/pull/7278))


### Build, CI and Tests
* Create CPPLINT.cfg [#7198](https://github.com/onnx/onnx/pull/7198)

### Documentation
* add trademark information (Update README.md) [#7189](https://github.com/onnx/onnx/pull/7189)
* Update RELEASE-MANAGEMENT.md (#7188)[https://github.com/onnx/onnx/pull/7188]
* Improve conditions in create_release.yml (#7186)
* Improve release document (OnnxReleases.md) (#7187)
Improve OnnxReleases.md (#7202)
add install command to OnnxReleases.md (#7204)
Add markdown file and diagram for in-place KV cache (#7205)



## Partner Repo issues:
