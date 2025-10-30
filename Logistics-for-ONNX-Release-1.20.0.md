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
* Update manylinux_2014 -> manylinux_2_28 (#7151)

### Spec and Operator
bump version to 1.20.0, opset to 25 (#7197)
fixed handling of empty inputs for the softmax operator (#7206)


### Reference Implementation
Fix division for integer dtype in reference implementation (#7203)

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
