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
|ConvInteger test data fix      | Needs a PR           | |
|Add python 3.9      | Needs a PR           | |

## Work items
| Desc | Owner | Status
|------------------------------|:------------:|:------------:|
|Validate opset 14 with ORT    | Ashwini Khade          | |
|Cut release branch     |           | |
|Validate release packages     |           | |
|Create release summary     |           | |

## Summary - operator updates for opset 14
| Op Name | PR | Validation status (whether it is validated with a runtime)
|------------------------------|:------------:|:------------:|
|    |           | |


# ONNX release notes template
# Key Updates

## Opset version n
[call out new ops vs updated ops and functions]

## API
[any changes affecting ONNX APIs]

## Infrastructure
[any architectural or infra related changes, including CIs, tests, etc]

## Bug fixes
[list of notable bug fixes not covered in sections above]

# Notes
[known issues/workarounds, installation/usage changes, dependency updates, etc]

# Contributors
Thanks to these individuals for their contributions in this release:
[list of contributors during release period]

