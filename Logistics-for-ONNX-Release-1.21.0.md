# ONNX Release 1.21.0

**Release Manager:** Sunny Anand (IBM)

## Timetable (plan)

* 02/17 - Create v1.21.0 release wiki
* 02/25 - Cut the release branch named `rel-1.21.0` from `main`
* 02/28 - Document key v1.21.0 changes for the release in this wiki
* 03/09 - 1.21.0rc1 is at https://pypi.org/project/onnx/
* 03/14 - Issues at partner repos
* 03/20 - 1.21.0rc2 is at https://pypi.org/project/onnx/
* 04/1 - Validation completion target for v1.21.0. 
* 04/10 - ONNX 1.21.0 release

## Updated Op list:

[BitCast](https://onnx.ai/onnx/operators/onnx__BitCast.html#bitcast-26), [CumProd](https://onnx.ai/onnx/operators/onnx__CumProd.html#cumprod-26)

## Key Updates:

### Breaking Changes and Deprecations
* Remove defunct model hub integration  by @andife in https://github.com/onnx/onnx/pull/7678
### Spec and Operator
* Revert opset 25 version bump by @titaiwangms in https://github.com/onnx/onnx/pull/7441
* Add 2 bit support to onnx by @vraspar in https://github.com/onnx/onnx/pull/7446
* Bump opset version to 26 by @titaiwangms in https://github.com/onnx/onnx/pull/7469
* Remove enforcement to node determinism attribute by @titaiwangms in https://github.com/onnx/onnx/pull/7473
* Export functions by @cyyever in https://github.com/onnx/onnx/pull/7505
* [Reland] Cumulative Product Operator by @titaiwangms in https://github.com/onnx/onnx/pull/7400
* Fix Div integer semantics to use trunc division by @MagellaX in https://github.com/onnx/onnx/pull/7585
* Clarify DFT behavior when inverse=True and onesided=True (irfft) by @simonbyrne in https://github.com/onnx/onnx/pull/7574
* Specify 0/0 case in LpNormalization by @titaiwangms in https://github.com/onnx/onnx/pull/7618
* Clarify NonMaxSuppression IoU threshold uses strict comparison by @Copilot in https://github.com/onnx/onnx/pull/7619
* Relax model domain requirement from MUST to SHOULD by @Copilot in https://github.com/onnx/onnx/pull/7668
* Add BitCast operator for bitwise type reinterpretation by @Copilot in https://github.com/onnx/onnx/pull/7527
### Reference Implementation
* Fix CenterCropPad: compare target shape with dimension, not axis index by @Copilot in https://github.com/onnx/onnx/pull/7522
* Vectorize sigmoid op implementation by @justinchuby in https://github.com/onnx/onnx/pull/7556
* Fixing verbose logging error at verbose=3 for reference_evaluator by @rothej in https://github.com/onnx/onnx/pull/7597
* Clean up reference evaluator tests by @VedantMadane in https://github.com/onnx/onnx/pull/7684
### Utilities and Tools
* Add version check for test_executable_permission_check by @andife in https://github.com/onnx/onnx/pull/7511
* Fix index out of bounds in version converter adapters by @rothej in https://github.com/onnx/onnx/pull/7493
* Fix default attribute values in shape inference by @matteosal in https://github.com/onnx/onnx/pull/7602
* Fix Softmax-family shape inference for scalar inputs by @MagellaX in https://github.com/onnx/onnx/pull/7625
* Fix/merge models value info  by @MagellaX in https://github.com/onnx/onnx/pull/7608
* Add version converter adapters for opset 15, 16, 17, 18 by @alexkvitkevich in https://github.com/onnx/onnx/pull/7677
* shape_inference: Validate expected size of scalar tensor in ParseData by @skottmckay in https://github.com/onnx/onnx/pull/7675
### Build, CI and Tests
* Force labels in PRs by @titaiwangms in https://github.com/onnx/onnx/pull/7442
* Fix reuse by @andife in https://github.com/onnx/onnx/pull/7463
* Change precedence from 'aggregate' to 'override' for generating scripts by @andife in https://github.com/onnx/onnx/pull/7458
* a) 3.14-dev -> 3.14, b) reduce template injection thread by @andife in https://github.com/onnx/onnx/pull/7461
* Export register functions by @cyyever in https://github.com/onnx/onnx/pull/7496
* Fix Python executable detection in virtual environments by @aoguntayo in https://github.com/onnx/onnx/pull/7485
* Merged Release Workflows for Windows by @Raghul-M in https://github.com/onnx/onnx/pull/7509
* Bump nanobind to 2.10.2 by @cyyever in https://github.com/onnx/onnx/pull/7479
* Fix freebsd build by @cyyever in https://github.com/onnx/onnx/pull/7518
* Revert ONNX CMake changes by @cyyever in https://github.com/onnx/onnx/pull/7515
* Export functions used in PyTorch by @cyyever in https://github.com/onnx/onnx/pull/7524
* Export protobuf symbols by @cyyever in https://github.com/onnx/onnx/pull/7525
* Fix CMAKE_ARGS parsing for windows compatibility by @hmaarrfk in https://github.com/onnx/onnx/pull/7532
* Replace deprecated github action "test-results-action" by @andife in https://github.com/onnx/onnx/pull/7552
* Wheels for python 3.14t by @andife in https://github.com/onnx/onnx/pull/7558
* Clarify permissions comment and update dependencies install by @andife in https://github.com/onnx/onnx/pull/7577
* Disable credential persistence in checkout action by @andife in https://github.com/onnx/onnx/pull/7578
* Update create_release.yml, different label options by @andife in https://github.com/onnx/onnx/pull/7081
* Fix "code injection via template expansion" (build mode in workflow) by @andife in https://github.com/onnx/onnx/pull/7584
* Add GitHub Actions workflow for dependency review by @andife in https://github.com/onnx/onnx/pull/7579
* Simplify conditions in workflow by @andife in https://github.com/onnx/onnx/pull/7588
* Add renovate for updating docker images by @andife in https://github.com/onnx/onnx/pull/7572
* CMake: improve nanobind discovery for offline builds by @MagellaX in https://github.com/onnx/onnx/pull/7530
* Build option for OpenSSF Compiler Hardening Flags by @andife in https://github.com/onnx/onnx/pull/7601
* Improve debugging for pr_checks by @andife in https://github.com/onnx/onnx/pull/7623
* Fixes pr checks by @andife in https://github.com/onnx/onnx/pull/7630
* improve condition in github workflows by @andife in https://github.com/onnx/onnx/pull/7658
* Add ONNX_INSTALL option to disable CMake installations by @Shadows-of-Fire in https://github.com/onnx/onnx/pull/7653
* Add update into main.yml by @titaiwangms in https://github.com/onnx/onnx/pull/7687
* Update check_urls.yml by @andife in https://github.com/onnx/onnx/pull/7716
### Documentation
* Update RELEASE-MANAGEMENT.md (time for release cut 1.21) by @andife in https://github.com/onnx/onnx/pull/7466
* Update rc version publish process by @andife in https://github.com/onnx/onnx/pull/7440
* Fix typos by @cyyever in https://github.com/onnx/onnx/pull/7478
* Clarify numpy version dependencies in requirements by @andife in https://github.com/onnx/onnx/pull/7488
* Add license information to check_pr_label.yml by @andife in https://github.com/onnx/onnx/pull/7489
* Deduplicate operator doc strings to reduce binary size by @MagellaX in https://github.com/onnx/onnx/pull/7531
* Clean up reference evaluator tests (#7098) by @sumit2303 in https://github.com/onnx/onnx/pull/7654
* fix wrong cmake version in Update RELEASE-MANAGEMENT.md by @andife in https://github.com/onnx/onnx/pull/7662
* Revise security vulnerability reporting guidelines by @andife in https://github.com/onnx/onnx/pull/7674
* update version in main for next release and also add missing version … by @Sunny-Anand in https://github.com/onnx/onnx/pull/7680
* bump VERSION_NUMBER in main branch by @Sunny-Anand in https://github.com/onnx/onnx/pull/7712
* remove link for check_urls action by @Sunny-Anand in https://github.com/onnx/onnx/pull/7713
* bump version for defs operator and schema after  main version bump by @Sunny-Anand in https://github.com/onnx/onnx/pull/7715
* Add Security Assurance Case document by @andife in https://github.com/onnx/onnx/pull/7679
### Other Changes
* Bump main to v1.21.0 by @titaiwangms in https://github.com/onnx/onnx/pull/7437
* Bump ruff from 0.13.3 to 0.14.3 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7447
* Bump actions/github-script from 7 to 8 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7452
* Bump actions/upload-artifact from 4.6.2 to 5.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7457
* Bump actions/download-artifact from 5.0.0 to 6.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7451
* Bump reviewdog/action-cpplint from 1.10.0 to 1.11.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7456
* Bump reviewdog/action-misspell from 1.26.3 to 1.27.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7449
* Bump prefix-dev/setup-pixi from 0.9.1 to 0.9.2 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7455
* Bump editorconfig-checker from 3.4.0 to 3.4.1 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7448
* Bump stefanzweifel/git-auto-commit-action from 6.0.1 to 7.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7450
* Bump fsfe/reuse-action from 5.0.0 to 6.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7453
* Bump github/codeql-action from 3.30.6 to 4.31.2 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7454
* supply chain security => adapt dependabot.yml by @andife in https://github.com/onnx/onnx/pull/7459
* Add persist-credentials option to checkout action by @andife in https://github.com/onnx/onnx/pull/7460
* Enable conversion from DataTypeSet into set[str] by @cyyever in https://github.com/onnx/onnx/pull/7481
* Update entrypoint.sh for improved syntax and checks by @andife in https://github.com/onnx/onnx/pull/7483
* Require ml_dtypes>=0.5.4 on s390x by @stliibm in https://github.com/onnx/onnx/pull/7484
* Fix cpplint warnings by @cyyever in https://github.com/onnx/onnx/pull/7482
* Remove empty line from requirements.txt by @andife in https://github.com/onnx/onnx/pull/7492
* Add copyright and SPDX license to workflow by @andife in https://github.com/onnx/onnx/pull/7490
* Bump ruff from 0.14.3 to 0.14.6 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7501
* Bump actions/checkout from 5.0.0 to 6.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7500
* Bump zizmorcore/zizmor-action from 0.2.0 to 0.3.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7499
* Bump ZedThree/clang-tidy-review from 0.21.0 to 0.22.2 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7497
* Bump clang-format from 21.1.2 to 21.1.6 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7503
* Bump types-protobuf from 6.30.2.20250822 to 6.32.1.20250918 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7353
* Add sanity checks for CLI arguments in entrypoint.sh by @andife in https://github.com/onnx/onnx/pull/7491
* Bump prefix-dev/setup-pixi from 0.9.2 to 0.9.3 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7498
* Add a tool to dump ONNX schema into yaml files by @cyyever in https://github.com/onnx/onnx/pull/7480
* More clang-tidy fixes by @cyyever in https://github.com/onnx/onnx/pull/7486
* Bump actions/checkout from 6.0.0 to 6.0.1 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7542
* Bump actions/stale from 10.1.0 to 10.1.1 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7545
* Bump github/codeql-action from 4.31.2 to 4.31.9 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7543
* Bump actions/upload-artifact from 5.0.0 to 6.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7548
* Bump actions/download-artifact from 6.0.0 to 7.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7541
* Bump actions/setup-python from 6.0.0 to 6.1.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7547
* Bump codecov/codecov-action from 5.5.1 to 5.5.2 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7544
* Bump ZedThree/clang-tidy-review from 0.22.2 to 0.22.3 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7546
* Bump stefanzweifel/git-auto-commit-action from 7.0.0 to 7.1.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7549
* Bump mypy from 1.18.2 to 1.19.1 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7540
* Bump clang-format from 21.1.6 to 21.1.8 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7538
* Bump ruff from 0.14.6 to 0.14.10 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7537
* remove cpplint rule "-readability/todo" from lint.yml by @andife in https://github.com/onnx/onnx/pull/7554
* Fix cpplint copyright warnings by @andife in https://github.com/onnx/onnx/pull/7553
* Update pixi.lock file by @cbourjau in https://github.com/onnx/onnx/pull/7555
* Update RELEASE-MANAGEMENT.md by @andife in https://github.com/onnx/onnx/pull/7559
* fix possible "code injection via template expansion" by @andife in https://github.com/onnx/onnx/pull/7576
* More tidy fixes by @cyyever in https://github.com/onnx/onnx/pull/7519
* Fix zizmor findings by @andife in https://github.com/onnx/onnx/pull/7581
* Improve lint and cpplint fixes by @andife in https://github.com/onnx/onnx/pull/7583
* Create release-verification.md by @andife in https://github.com/onnx/onnx/pull/7595
* Update renovate config by @andife in https://github.com/onnx/onnx/pull/7600
* Keep non-tensor type information in IR by @take-cheeze in https://github.com/onnx/onnx/pull/7592
* Fix create_releases.yml by @andife in https://github.com/onnx/onnx/pull/7605
* Ignore .pb files from github language classification by @justinchuby in https://github.com/onnx/onnx/pull/7606
* lint copyright header by @andife in https://github.com/onnx/onnx/pull/7611
* IR: Add API to generate unique name for consistency by @take-cheeze in https://github.com/onnx/onnx/pull/7609
* Update RELEASE-MANAGEMENT.md by @andife in https://github.com/onnx/onnx/pull/7613
* Fix pr_checks by @andife in https://github.com/onnx/onnx/pull/7607
* add missing includes (cpplint highlighted) by @andife in https://github.com/onnx/onnx/pull/7621
* Fix cpplint warnings by @cyyever in https://github.com/onnx/onnx/pull/7622
* fix cpplint findings by @andife in https://github.com/onnx/onnx/pull/7624
* Checks a filename is not a symlink by @xadupre in https://github.com/onnx/onnx/pull/7628
* Rename pr_checks_comment.yml to pr_checks_post.yml by @andife in https://github.com/onnx/onnx/pull/7632
* Bump ZedThree/clang-tidy-review from 0.22.3 to 0.23.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7638
* Bump actions/setup-python from 6.1.0 to 6.2.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7641
* Bump actions/checkout from 6.0.1 to 6.0.2 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7637
* Bump actions/download-artifact from 4.1.9 to 7.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7640
* Bump editorconfig-checker from 3.4.1 to 3.6.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7636
* Bump zizmorcore/zizmor-action from 0.3.0 to 0.4.1 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7639
* Bump actions/upload-artifact from 4.6.1 to 6.0.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7642
* Bump ruff from 0.14.10 to 0.14.14 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7635
* Bump types-protobuf from 6.32.1.20250918 to 6.32.1.20251210 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7539
* Fix wrong use of compile options introduced for hardening (Update Utils.cmake) by @andife in https://github.com/onnx/onnx/pull/7633
* RFC template for large proposals by @cbourjau in https://github.com/onnx/onnx/pull/7594
* Fix cpplint warnings by @cyyever in https://github.com/onnx/onnx/pull/7626
* Verifies an external file is valid when saving an external tensor by @xadupre in https://github.com/onnx/onnx/pull/7627
* Apply C++17 features and remove __ANDROID__ in onnx/string_utils.h by @cyyever in https://github.com/onnx/onnx/pull/7649
* fix cpplint issues by @andife in https://github.com/onnx/onnx/pull/7650
* remove thirdparty by @andife in https://github.com/onnx/onnx/pull/7655
* Add Copyright Header by @andife in https://github.com/onnx/onnx/pull/7656
* Update CODEOWNERS by @andife in https://github.com/onnx/onnx/pull/7669
* Update release logistics instructions in OnnxReleases.md by @andife in https://github.com/onnx/onnx/pull/7676
* IR: Fix use after free in eraseInitializerAndInput by @take-cheeze in https://github.com/onnx/onnx/pull/7614
* Improve external data file handling by @titaiwangms in https://github.com/onnx/onnx/pull/7686
* Bump zizmorcore/zizmor-action from 0.4.1 to 0.5.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7709
* Bump actions/stale from 10.1.1 to 10.2.0 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7710
* Bump parkerbxyz/suggest-changes from 3.0.3 to 3.0.4 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7708
* Bump actions/dependency-review-action from 98884d411b0f1c583e5ee579e7e897d4623019c2 to 57a3d46a7be2c2e259fa3284ffc501296337f2ac by @dependabot[bot] in https://github.com/onnx/onnx/pull/7706
* Bump github/codeql-action from 4.31.9 to 4.32.4 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7705
* Bump prefix-dev/setup-pixi from 0.9.3 to 0.9.4 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7707
* Bump types-protobuf from 6.32.1.20251210 to 6.32.1.20260221 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7704
* Extend parser/printer to support quoted strings as symbolic dims by @Copilot in https://github.com/onnx/onnx/pull/7699
* Bump ruff from 0.14.14 to 0.15.2 by @dependabot[bot] in https://github.com/onnx/onnx/pull/7703
* Improve external data file handling - onnx.load by @titaiwangms in https://github.com/onnx/onnx/pull/7717


## Partner Repo issues:
* https://github.com/microsoft/onnxruntime/issues/27586 — onnxruntime issue
* https://github.com/pytorch/pytorch/issues/176815 — PyTorch issue
* https://github.com/onnx/tensorflow-onnx/issues/2446 - Tensorflow-onnx
* https://github.com/onnx/onnx-tensorrt/issues/1049 - onnx-tensorrt
* https://github.com/onnx/sklearn-onnx/issues/1245 - sklearn-onnx
* https://github.com/microsoft/onnxconverter-common/issues/332 - onnxconverter-common
* https://github.com/onnx/onnxmltools/issues/760 - onnxmltools
* https://github.com/Quantco/spox/issues/283 - spox
* https://github.com/conda-forge/onnx-feedstock/issues/142 - onnx-feedstock