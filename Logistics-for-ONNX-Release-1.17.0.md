# ONNX Release 1.17.0

**Release Manager:** Raghavan Naresh Sarangapani

**Target Release date**: 08/20/2024

## Timetable (plan)

* 08/05 - Create [v1.17.0 release wiki](https://github.com/onnx/onnx/wiki/Logistics-for-ONNX-Release-1.17.0) with release schedule. (done)
* 08/05 - Create main-1.17.0-prep branch and update version changes (in progress)
* 08/05 - Document key v1.17.0 changes for the release in this wiki. (in progress)
* 08/06 - Cut the release branch named `rel-1.17.0` from `main`
    * All PRs with [1.17 milestone](https://github.com/onnx/onnx/pulls?q=is%3Apr+is%3Aopen+milestone%3A1.17+) must be validated and merged by this date. (done)
    * Only bug / regression fixes allowed in `rel-1.17.0` after branch cut
    * 08/06 - create a pr to set VERSION_NUMBER content: 1.17.0rc1 and merge to `rel-1.17.0` branch
    * 08/06 - create a pr to bump VERSION_NUMBER to 1.18.0 in `main` branch
        * opset version will be bumped up once new/updated ops are added.
* 08/09 - Create test packages for v1.17.0rc1
* 08/09 - Create test packages for v1.17.0rc2
* Once validation is completed: (dates tentative based validation completion)
    * 08/20 - create a pr to set VERSION_NUMBER content: 1.17.0 and merge to `rel-1.17.0` branch
    * 08/20 - 1.17.0 Official Release

### References
* [Drafting ONNX Releases](https://github.com/onnx/onnx/blob/master/docs/OnnxReleases.md)

## Changelog

### Key Updates
* `ai.onnx` Opset 22

### New operators introduced in ai.onnx opset 22
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Operator updates in ai.onnx opset 22
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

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
| (#) | [](https://github.com/onnx/onnx/pull/) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |


### Test improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Migrate CI to use Github Actions (#6075) | [6075](https://github.com/onnx/onnx/pull/6075) | |
| Add shape inference test for custom op (#6068) | [6068](https://github.com/onnx/onnx/pull/6068) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |


### Documentation updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
| Fix typos in the comments and documentation (#5944) | [5944](https://github.com/onnx/onnx/pull/5944) | |
| Add more partner projects to be notified about new releases (#6042) | [6042](https://github.com/onnx/onnx/pull/6042) | |
| Update release process documentation (#6043) | [6043](https://github.com/onnx/onnx/pull/6043) | |
| Update CI pipeline README (#6086) | [6086](https://github.com/onnx/onnx/pull/6086) | |
| (#) | [](https://github.com/onnx/onnx/pull/) | |


### Security updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
None

### Deprecation notice

### Partner validation requests

# Contributors
To get contributors: 
* Use [script](https://gist.github.com/abock/30fc4e8b1fd1e879e113597ff536aa35) written by [Aaron Bockover](https://github.com/abock).
* To generate an approximate list before the release branch is cut, use: `--git-branch main --since-latest-tag` instead.
    ```
    cd <ONNX_REPO_DIRECTORY>
    wget https://gist.github.com/abock/30fc4e8b1fd1e879e113597ff536aa35/raw/2b588790a5b8b2ba2bee047bc56fef8b2d378ae7/contributor-list.py
    GITHUB_TOKEN="YOUR_TOKEN" python contributor-list.py --github-repo-owner onnx --github-repo-name onnx --git-branch rel-1.17.0 --since-ref 
    v1.16.0
    ```

Thanks to these individuals for their contributions in this release since last 1.16.0 release:

