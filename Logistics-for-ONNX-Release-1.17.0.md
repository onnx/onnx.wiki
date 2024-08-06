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

### New operators introduced in ai.onnx opset 21
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Operator updates in ai.onnx opset 21
| Op Name | Description |Validation status | ONNX PR 
|---------|:-------------------------:|:------------:|:------------:|
None

### Function updates in ai.onnx opset 21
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
None

### Test improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
None

### Documentation updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|
None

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

