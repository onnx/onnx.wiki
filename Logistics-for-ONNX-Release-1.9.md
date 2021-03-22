# ONNX Release 1.9 
**Release Manager:** Michal Karzynski  
**Target Release date:** Week of 04/12/21

## Timeline
03/25 - finish implementation of opset14 in ORT  
03/31 - Cut ONNX release branch, update ORT to commitid of release branch  
04/02 - ONNX release candidate published in pypi test| validation in ORT | community validation | converters validation  
04/12 - Ready for ONNX release  

## Pending PRs
| Desc                         | Status       | PR       
|------------------------------|:------------:|:------------:|
|ONNX Parser    | In process          | https://github.com/onnx/onnx/pull/3194|
|External Data Helper Updates      | Ready for review          | https://github.com/onnx/onnx/pull/3280|
|Selective Schema Loading      | In review           | https://github.com/onnx/onnx/pull/3266|
|BatchNorm op update      | In process           | https://github.com/onnx/onnx/pull/3333|
|ConvInteger test data fix      | In review           | https://github.com/onnx/onnx/pull/3340 |
|Add python 3.9      | PR ready            | https://github.com/onnx/onnx/pull/3352 |
|Deprecate python 3.5      | PR ready           | https://github.com/onnx/onnx/pull/3353 |
|Reduce package size for Linux and Mac | PR ready to review | https://github.com/onnx/onnx/pull/3337
|Hardswish op | PR ready to review | https://github.com/onnx/onnx/pull/3332


## Work items
| Desc | Owner | Status
|------------------------------|:------------:|:------------:|
|Validate opset 14 with ORT    | Ashwini Khade          | |
|Cut release branch     |           | |
|Validate release packages     |           | |
|Create release summary     |           | |

## Summary - operator updates for opset 14
| Op Name | Validation status | PR
|------------------------------|:------------:|:------------:|
|CumSum | Not Started | https://github.com/onnx/onnx/pull/3195
|Relu | Not Started  | https://github.com/onnx/onnx/pull/3141
|Reshape | Not Started | https://github.com/onnx/onnx/pull/3113
|GRU | Not Started | https://github.com/onnx/onnx/pull/3217
|LSTM | Not Started | https://github.com/onnx/onnx/pull/3217
|RNN | Not Started | https://github.com/onnx/onnx/pull/3217
|Trilu | Not Started | https://github.com/onnx/onnx/pull/3291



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

