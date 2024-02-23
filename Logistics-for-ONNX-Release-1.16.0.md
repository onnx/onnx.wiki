# ONNX Release 1.16.0

**Release Manager:** Charles Volzka

**Target Release date**: 03/18/2023

## Timetable (plan)

* 02/19 - Create [v1.16.0 release wiki](https://github.com/onnx/onnx/wiki/Logistics-for-ONNX-Release-1.16.0) with release schedule. (done)
* 02/20 - merge https://github.com/onnx/onnx/pull/5947 (prepare for rel-1.16.0) (in progress)
* 02/23 - Document key v1.16.0 changes for the release in this wiki. (in progress)
* 02/26 - Cut the release branch named `rel-1.16.0` from `main`
    * All PRs with [1.16 milestone](https://github.com/onnx/onnx/pulls?q=is%3Apr+is%3Aopen+milestone%3A1.16) must be validated and merged by this date.
    * Only bug / regression fixes allowed in `rel-1.16.0` after branch cut
    * 02/26 - create a pr to set VERSION_NUMBER content: 1.16.0rc1 and merge to `rel-1.16.0` branch
    * 02/26 - create a pr to bump VERSION_NUMBER to 1.17.0 in `main` branch
        * opset version will be bumped up once new/updated ops are added.
* 02/27 - Create test packages for v1.16.0rc1
* Once validation is completed: (dates tentative based validation completion)
    * 03/15 - create a pr to set VERSION_NUMBER content: 1.16.0 and merge to `rel-1.16.0` branch
    * 03/18 - 1.16.0 Official Release

### References
* [Drafting ONNX Releases](https://github.com/onnx/onnx/blob/master/docs/OnnxReleases.md)

## Changelog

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

### CI improvements
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|

### Documentation updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|

### Security updates
| Description | PR | Status | Notes |      
|--------------------------------------|:------:|:------------:|:------------:|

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

