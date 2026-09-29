# ONNX Release 1.23.0

**Release Manager:** Sahar Fatima (Intel)

## Timetable (plan)

* 08/26 - Create v1.23.0 release wiki
* 09/1 - Cut the release branch named `rel-1.23.0` from `main`
* 09/1 - Document key v1.23.0 changes for the release in this wiki
* 09/2 - RC1 Package pushed to PyPi.org
* 09/2 - Partner Repo Issues Created
* 09/18 - Release 1.23. Confirmed
* 09/29 - Release 1.23.1 Bug Fix Release

## Updated Op list:

```
BitShift, Cast, Celu, Compress, DepthToSpace, DequantizeLinear, Einsum, Mod,
OneHot, Optional, OptionalGetElement, OptionalHasElement, QuantizeLinear,
ReduceLogSum, ReduceLogSumExp, ReverseSequence, SpaceToDepth, SwiGLU, Unique
```

## Key Updates:
### IR Version 14
IR is bumped from **13->14**

### Spec and Operators

* Fix heap buffer over-read in Conv/Pool shape inference for weight rank mismatch by @Copilot in https://github.com/onnx/onnx/pull/8037
* Address shape inference issues in Conv by @yuslepukhin in https://github.com/onnx/onnx/pull/8051
* Fix xcode build by @cbourjau in https://github.com/onnx/onnx/pull/8056
* Fix annotated float attrs parsed from int literals by @fengjikui in https://github.com/onnx/onnx/pull/8065
* Add unifyInputShape/unifyInputShapePrefix as InferenceContext methods and simplify op shape inference by @gramalingam in https://github.com/onnx/onnx/pull/8063
* checker: validate ConvTranspose input channels are divisible by group by @jeevan6996 in https://github.com/onnx/onnx/pull/7821
* Pass non-null pointer params by reference in internal C++ helpers by @cyyever in https://github.com/onnx/onnx/pull/8105
* Re-back StringRange with std::string_view by @cyyever in https://github.com/onnx/onnx/pull/8110
* Fix locale-dependent float parsing in C++ parser by @yuslepukhin in https://github.com/onnx/onnx/pull/8112
* Add Celu-28 with float16/bfloat16/double support by @cyyever in https://github.com/onnx/onnx/pull/8107
* Modernize ONNX text parser to use std::string_view by @cyyever in https://github.com/onnx/onnx/pull/8115
* Apply C++ Core Guidelines cleanups and enable zero-noise clang-tidy checks by @cyyever in https://github.com/onnx/onnx/pull/8126
* Remove redundant C++ code in defs and shape inference by @cyyever in https://github.com/onnx/onnx/pull/8125
* Collapse redundant shape-inference helper overloads by @cyyever in https://github.com/onnx/onnx/pull/8130
* Guard against null schema in FunctionExpandHelper by @cyyever in https://github.com/onnx/onnx/pull/8127
* Lint ONNX headers via clang-tidy and fix exposed warnings by @cyyever in https://github.com/onnx/onnx/pull/8132
* Make ONNX_ASSERT* type-safe with std::stringstream by @cyyever in https://github.com/onnx/onnx/pull/8118
* Give a clear error for unknown ops in the version converter by @cyyever in https://github.com/onnx/onnx/pull/8117
* Migrate IR graph node/value ownership to std::unique_ptr by @cyyever in https://github.com/onnx/onnx/pull/8134
* Enable clang-tidy macro-parentheses and init-variables checks by @cyyever in https://github.com/onnx/onnx/pull/8144
* Use int64_t for version values in internal shape-inference plumbing by @cyyever in https://github.com/onnx/onnx/pull/8149
* Validate Scan num_scan_inputs to prevent shape-inference underflow by @cyyever in https://github.com/onnx/onnx/pull/8114
* fix(version_converter): harden Scan adapters and domain-index lookup against malformed models by @andife in https://github.com/onnx/onnx/pull/8084
* Enable more clang-tidy checks by @cyyever in https://github.com/onnx/onnx/pull/8148
* Make the text parser and printer locale-independent and float round-trip exact by @cyyever in https://github.com/onnx/onnx/pull/8195
* docs: clarify Transpose operator spec by @pctablet505 in https://github.com/onnx/onnx/pull/8197
* docs: update release tracking docs for the 1.22.0 release by @andife in https://github.com/onnx/onnx/pull/8190
* Preserve inputs with no shape in Scan 8 -> 9 by @mcollinswisc in https://github.com/onnx/onnx/pull/8216
* Mark Range operator as deterministic by @take-cheeze in https://github.com/onnx/onnx/pull/8232
* Enable cppcoreguidelines-narrowing-conversions by @cyyever in https://github.com/onnx/onnx/pull/8147
* Fix CI failures on main after the sanitizer PR by @cyyever in https://github.com/onnx/onnx/pull/8235
* fix: validate raw_data alignment in ParseData before resize/memcpy by @andife in https://github.com/onnx/onnx/pull/8032
* Fix OneHot shape inference when depth is empty by @cbourjau in https://github.com/onnx/onnx/pull/8177
* Add Resize 18 to 17 version converter adapter by @napronald in https://github.com/onnx/onnx/pull/8209
* Enable modernize-concat-nested-namespaces by @cyyever in https://github.com/onnx/onnx/pull/8150
* Fix clang-tidy CI issue by @cbourjau in https://github.com/onnx/onnx/pull/8256
* docs: fix ScatterND updates shape formula by @uditjainstjis in https://github.com/onnx/onnx/pull/8212
* Fix raw_data heap overflow in ParseData and modernize to C++17 STL by @cyyever in https://github.com/onnx/onnx/pull/8109
* Enable more clang-tidy checks by @cyyever in https://github.com/onnx/onnx/pull/8259
* fix: use int64_t and overflow-checked arithmetic in shape inference by @andife in https://github.com/onnx/onnx/pull/8031
* Update hasInput and hasOutput methods of InferenceContextImpl by @gramalingam in https://github.com/onnx/onnx/pull/8271
* Make opaque type unconditional by @gramalingam in https://github.com/onnx/onnx/pull/8269
* Fix shape inference overflow by @andife in https://github.com/onnx/onnx/pull/8277
* docs(defs): clarify Einsum spec supports upper-case letters as distinct symbols by @Copilot in https://github.com/onnx/onnx/pull/8258
* Fix b_zero_point for int8 in QLinearMatMul 3D test case by @Copilot in https://github.com/onnx/onnx/pull/7991
* fix(shape_inference): reject zero scalar SplitToSequence split by @arcz in https://github.com/onnx/onnx/pull/8322
* fix(shape_inference): bound inferred rank materialization by @arcz in https://github.com/onnx/onnx/pull/8321
* docs: clarify spurious unknown variable in 'Slice' operator by @BW-SK in https://github.com/onnx/onnx/pull/8335
* fix(printer): print float16 initializer data by @OllieinCanada in https://github.com/onnx/onnx/pull/8308
* fix(printer): decode all fixed-width raw_data types by @cyyever in https://github.com/onnx/onnx/pull/8337
* Fix Unique backend test output shapes by @DarkBall123 in https://github.com/onnx/onnx/pull/8180
* fix(docs): restore operator examples by @kiwigitops in https://github.com/onnx/onnx/pull/8332
* fix: guard ExtendSupportedTypes against missing output in version converter by @andife in https://github.com/onnx/onnx/pull/8274
* Fix inconsistent indentation in OperatorStatus enum by @andife in https://github.com/onnx/onnx/pull/8357
* fix(shape_inference): validate TreeEnsemble leaf weight rank by @arcz in https://github.com/onnx/onnx/pull/8336
* Fix encodeTensor missing FLOAT8E8M0 case in IR pb converter by @andife in https://github.com/onnx/onnx/pull/8369
* Attention (opset 23/24): fix bf16 type mismatch in causal-mask and padding-mask paths by @Copilot in https://github.com/onnx/onnx/pull/7840
* feat: add FLOAT6E2M3 and FLOAT6E3M2 quantization data types by @andife in https://github.com/onnx/onnx/pull/8349
* feat(defs): support bfloat16 in Compress and related ops by @Copilot in https://github.com/onnx/onnx/pull/8078
* Add `mode` attribute (DCR/CRD) to SpaceToDepth in opset 28, add function bodies to SpaceToDepth and DepthToSpace by @Copilot in https://github.com/onnx/onnx/pull/7848
* Allow float input to Mod when fmod=0 by @Copilot in https://github.com/onnx/onnx/pull/7521
* Add Einsum-28 with bfloat16 support by @mcollinswisc in https://github.com/onnx/onnx/pull/8313
* Add BitShift-28 with signed integer type support by @mcollinswisc in https://github.com/onnx/onnx/pull/8270
* refactor(defs): centralize shared schema docs by @justinchuby in https://github.com/onnx/onnx/pull/8387
* fix(checker): reject non-canonical FLOAT6 encodings by @justinchuby in https://github.com/onnx/onnx/pull/8386
* feat(defs): support all IR14 types in Optional ops by @youzow3 in https://github.com/onnx/onnx/pull/8176
* fix(defs): restrict ReduceLogSum operators to float types in opset 28 by @malakazlan in https://github.com/onnx/onnx/pull/8384

### Utilities and Test

* Fix make_attribute_ref to set ref_attr_name by @devin-lai in https://github.com/onnx/onnx/pull/8009
* fix: validate packed sub-byte tensor payload size in checker by @andife in https://github.com/onnx/onnx/pull/8038
* fix: validate packed tensor dims against payload size in _unpack_4bit and _unpack_2bit by @andife in https://github.com/onnx/onnx/pull/8033
* Simplify cpp2py_export.cc binding boilerplate and fix get_symbolic_input caster by @cyyever in https://github.com/onnx/onnx/pull/8060
* Align Python MAXIMUM_PROTOBUF with C++ 2GiB-1 parser limit by @cyyever in https://github.com/onnx/onnx/pull/8106
* Catch all exceptions in the noexcept proto from_python caster by @cyyever in https://github.com/onnx/onnx/pull/8116
* Fix SEGV on undefined graph output in graphProtoToGraph by @cyyever in https://github.com/onnx/onnx/pull/8121
* Clean up InlinerImpl: drop unnecessary virtual, dedup function removal by @cyyever in https://github.com/onnx/onnx/pull/8131
* Remove dead Node cloning extension points by @cyyever in https://github.com/onnx/onnx/pull/8133
* Remove dead code in replace_constants by @cyyever in https://github.com/onnx/onnx/pull/8136
* Detect model-local function cycles reachable through control-flow subgraphs by @titaiwangms in https://github.com/onnx/onnx/pull/8171
* Remove onnx.tools.net_drawer from repository by @andife in https://github.com/onnx/onnx/pull/8129
* Preserve doc_string on Value in IR pb converter by @take-cheeze in https://github.com/onnx/onnx/pull/8205
* improve checker which fails on a particular mismatch between type and shape by @xadupre in https://github.com/onnx/onnx/pull/8211
* fix(common): route tensor dim errors through throw_tensor_error by @rvandermeulen in https://github.com/onnx/onnx/pull/8220
* Add dispatchable workflow to compile and test onnxruntime against PR by @cbourjau in https://github.com/onnx/onnx/pull/8233
* Remove node test artifacts by @cbourjau in https://github.com/onnx/onnx/pull/7959
* Validate offset in save_external_data function by @cbourjau in https://github.com/onnx/onnx/pull/8260
* fix: avoid non-portable pointer NTTP in ScopedResource by @andife in https://github.com/onnx/onnx/pull/8279
* Fix warnings from docs-build and ensure we fail on warnings in the future by @cbourjau in https://github.com/onnx/onnx/pull/8294
* Make Graph::isNameUnique() O(1) for the common case by @take-cheeze in https://github.com/onnx/onnx/pull/8310
* fix(shape_inference): handle missing function inputs in subgraphs by @arcz in https://github.com/onnx/onnx/pull/8305
* Raise on malformed proto bytes instead of ignoring parse failure by @andife in https://github.com/onnx/onnx/pull/8318
* fix(shape_inference): prevent use-after-scope during function inference by @arcz in https://github.com/onnx/onnx/pull/8303
* fix(version_converter): prevent initializer-name use-after-free by @arcz in https://github.com/onnx/onnx/pull/8334
* Close check_tensor size-validation gap for six field families by @andife in https://github.com/onnx/onnx/pull/8319
* Fix LoadProtoFromPath's byte-at-a-time file read by @take-cheeze in https://github.com/onnx/onnx/pull/8345
* Fix copyMetadata() corrupting unknown rank into rank-0 by @take-cheeze in https://github.com/onnx/onnx/pull/8350
* Add Value/Node::hasUsesInCurrentGraph(): O(1) alternative to uses()/hasUses() by @take-cheeze in https://github.com/onnx/onnx/pull/8346
* Fix Mingw/Windows build failure from OPTIONAL macro clash in path.h by @pujitha24 in https://github.com/onnx/onnx/pull/8361
* fix(version_converter): validate Captured node outputs by @arcz in https://github.com/onnx/onnx/pull/8329
* Update shape inference test to use check type option by @gramalingam in https://github.com/onnx/onnx/pull/8323
* fix(version_converter): validate Reshape output in Softmax downgrade by @arcz in https://github.com/onnx/onnx/pull/8326
* fix(shape_inference): prevent use-after-scope during node inference by @arcz in https://github.com/onnx/onnx/pull/8330
* fix(inliner): handle Constant nodes without outputs by @arcz in https://github.com/onnx/onnx/pull/8325
* fix(shape_inference): reject Split nodes with no outputs by @arcz in https://github.com/onnx/onnx/pull/8328
* fix(shape_inference): prevent Einsum ellipsis-rank segfault by @Mohit-Ak in https://github.com/onnx/onnx/pull/8273

### Reference Implementation

* Fix Attention is_causal causal-mask alignment + composed is_causal/attn_mask NaN robustness for external (static) KV cache (#8054) by @titaiwangms in https://github.com/onnx/onnx/pull/8068
* reference: OneHot out-of-range indices map to off_value by @cyyever in https://github.com/onnx/onnx/pull/8113
* Fix ScatterND reference impl for min/max with multi-axis indices by @Ankita7033 in https://github.com/onnx/onnx/pull/8099
* Register latest QuantizeLinear and DequantizeLinear reference implementations by @napronald in https://github.com/onnx/onnx/pull/8182
* Consolidate test file naming to *_test.py convention by @andife in https://github.com/onnx/onnx/pull/8186
* reference: accept sorted=0 in TopK by @cyyever in https://github.com/onnx/onnx/pull/8194
* Add SwiGLU as a function-op by @gramalingam in https://github.com/onnx/onnx/pull/8202
* QuantizeLinear reference implementation turns -0.0 into +0.0 for no-Inf/NaN low-precision float type by @loonister1 in https://github.com/onnx/onnx/pull/8230
* Set PLR0913/PLR0917 thresholds and fix RUF036 by @cyyever in https://github.com/onnx/onnx/pull/8252
* Add tests for direction attribute of RNN ops by @mcollinswisc in https://github.com/onnx/onnx/pull/7935
* Fix GatherElements output shape for empty indices by @kiwigitops in https://github.com/onnx/onnx/pull/8298
* fix(reference): handle scalar NonZero inputs by @kiwigitops in https://github.com/onnx/onnx/pull/8296
* fix(reference): handle empty and non-contiguous Gather indices by @kiwigitops in https://github.com/onnx/onnx/pull/8306
* Fix ReduceMax on empty boolean tensors by @kiwigitops in https://github.com/onnx/onnx/pull/8312
* fix(reference): handle zero-length ReverseSequence slices by @kiwigitops in https://github.com/onnx/onnx/pull/8304
* Support higher-rank ScatterElements evaluation by @kiwigitops in https://github.com/onnx/onnx/pull/8299
* Add local_window_size attribute to Attention opset 25 by @FuZoe in https://github.com/onnx/onnx/pull/8108
* fix(reference): reject out-of-range Concat axes by @arcz in https://github.com/onnx/onnx/pull/8327
* Fix TensorScatter circular mode wrapping non-sequence coordinates by @justinchuby in https://github.com/onnx/onnx/pull/8353
* Runtime checks of shape annotations in reference evaluator by @gramalingam in https://github.com/onnx/onnx/pull/8307
* fix(reference): use accurate exponential functions by @Copilot in https://github.com/onnx/onnx/pull/8355
* perf(reference): vectorize Conv implementation by @Copilot in https://github.com/onnx/onnx/pull/8366

### Build CI and Tests

* Update renovate config for Pixi lock file update by @cbourjau in https://github.com/onnx/onnx/pull/8022
* Remove redundant min-deps tests in release process by @cbourjau in https://github.com/onnx/onnx/pull/8034
* feat: add OSS-Fuzz harnesses under onnx/fuzz/ by @andife in https://github.com/onnx/onnx/pull/8052
* feat(fuzz): add seed corpus for fuzz_shape_inference by @MuhammedHussein17 in https://github.com/onnx/onnx/pull/8062
* Replace windows-latest with windows-2022 to fix CI by @cbourjau in https://github.com/onnx/onnx/pull/8074
* feat(fuzz): add fuzz_compose harness for onnx.compose by @MuhammedHussein17 in https://github.com/onnx/onnx/pull/8067
* Change typing_extensions version in pyproject.toml by @andife in https://github.com/onnx/onnx/pull/8088
* Update dependabot.yml by @andife in https://github.com/onnx/onnx/pull/8089
* Use a cache for the link checker by @cbourjau in https://github.com/onnx/onnx/pull/8098
* Bump version number to 1.23.0 by @andife in https://github.com/onnx/onnx/pull/8102
* Add topological-gap seeds to version converter fuzz corpus by @cyyever in https://github.com/onnx/onnx/pull/8122
* Bump nanobind to v2.13.0 and fix Renovate tracking by @andife in https://github.com/onnx/onnx/pull/8151
* Clean-up tests by @cbourjau in https://github.com/onnx/onnx/pull/8154
* Fix pyodide/emscripten CMake configure after nanobind 2.13.0 bump by @andife in https://github.com/onnx/onnx/pull/8157
* Bump minimum required protobuf version from 4.25.1 to 6.31.1 by @andife in https://github.com/onnx/onnx/pull/8153
* feat(fuzz): add missing fuzz_compose harness and CI smoke test by @andife in https://github.com/onnx/onnx/pull/8158
* test: fix two copy-paste bugs that left code paths untested by @cyyever in https://github.com/onnx/onnx/pull/8159
* Fix Python test bugs by @cyyever in https://github.com/onnx/onnx/pull/8160
* Migrate to pytest's asserts by @cbourjau in https://github.com/onnx/onnx/pull/8155
* Replace `unittest.TestCase.subTest` with `pytest.mark.parametrize` by @cbourjau in https://github.com/onnx/onnx/pull/8162
* Add loop test case with static loop bound by @gramalingam in https://github.com/onnx/onnx/pull/8146
* Fix failing CI by @cbourjau in https://github.com/onnx/onnx/pull/8167
* Update shape inference tests to use parser by @gramalingam in https://github.com/onnx/onnx/pull/8168
* Replace setUp tearDown methods with pytest fixtures by @cbourjau in https://github.com/onnx/onnx/pull/8163
* Replace unittest.mock with pytest's Monkeypatch by @cbourjau in https://github.com/onnx/onnx/pull/8164
* Bump protobuf/abseil-cpp versions used to build protobuf from source in CI by @andife in https://github.com/onnx/onnx/pull/8172
* Replace parameterized with pytest by @cbourjau in https://github.com/onnx/onnx/pull/8170
* Build Pyodide wheel for Python 3.14 by @metalmancode in https://github.com/onnx/onnx/pull/8192
* Raise macOS wheel deployment target to 13.3 for better C++17 support by @cyyever in https://github.com/onnx/onnx/pull/8201
* Add Pad shape inference coverage for value_ints by @nightcityblade in https://github.com/onnx/onnx/pull/8206
* ci: enable ASan container-overflow detection by @andife in https://github.com/onnx/onnx/pull/8213
* docs: recommend Conventional Commits for agent-authored PR titles by @andife in https://github.com/onnx/onnx/pull/8188
* Remove submodules option from checkout step by @andife in https://github.com/onnx/onnx/pull/8226
* ci: add Linux GCC/Clang build with exceptions disabled by @andife in https://github.com/onnx/onnx/pull/8225
* Add TSAN and TypeSAN sanitizer support; fix ASAN CI env-var propagation by @cyyever in https://github.com/onnx/onnx/pull/7471
* Set lower bounds in requirements-dev.txt by @cbourjau in https://github.com/onnx/onnx/pull/8178
* Move tests from /onnx/test to /tests by @cbourjau in https://github.com/onnx/onnx/pull/8253
* docs: require labels on agent-authored PRs by @andife in https://github.com/onnx/onnx/pull/8285
* Bump nanobind to v2.14.0 by @andife in https://github.com/onnx/onnx/pull/8302
* Remove dormant install_test.yml by @andife in https://github.com/onnx/onnx/pull/8316
* test: fix typo flagged by the typos lint hook by @cyyever in https://github.com/onnx/onnx/pull/8339
* ci: ignore link-checker URLs that block automated requests by @cyyever in https://github.com/onnx/onnx/pull/8338
* Remove pixi-shim.py by @cbourjau in https://github.com/onnx/onnx/pull/8264
* Add onnx_proto_headers target to depend on generated proto C++ files by @pujitha24 in https://github.com/onnx/onnx/pull/8360

### Documentation

* Add ROADMAP.md: 12-month roadmap template for SIGs and Working Groups by @andife in https://github.com/onnx/onnx/pull/8030
* Expand roadmap with SIG details for 2026-2027 by @andife in https://github.com/onnx/onnx/pull/8059
* Update operator sig roadmap by @gramalingam in https://github.com/onnx/onnx/pull/8070
* Update screenshot with correct configuration by @cbourjau in https://github.com/onnx/onnx/pull/8073
* fix doc: pybind -> nanobind by @andife in https://github.com/onnx/onnx/pull/8083
* Add C-API definition to roadmap by @cbourjau in https://github.com/onnx/onnx/pull/8097
* Add jax2onnx to converter documentation by @enpasos in https://github.com/onnx/onnx/pull/8103
* Update ROADMAP.md by @andife in https://github.com/onnx/onnx/pull/8120
* Simplified security assurance and disclosure handling by @cbourjau in https://github.com/onnx/onnx/pull/8100
* fix calender link description (working-groups.md) by @andife in https://github.com/onnx/onnx/pull/7663
* docs: Refresh CONTRIBUTING/README docs and move Model Zoo links to Hugging Face by @andife in https://github.com/onnx/onnx/pull/8123
* Cross-link CONTRIBUTING/SECURITY from CLAUDE.md, require passing lint, add AGENTS.md by @andife in https://github.com/onnx/onnx/pull/8187
* docs: add REUSE annotation for AGENTS.md symlink by @andife in https://github.com/onnx/onnx/pull/8224
* Update RELEASE-MANAGEMENT.md by @andife in https://github.com/onnx/onnx/pull/8234
* docs: correct model validation assurances by @andife in https://github.com/onnx/onnx/pull/8276
* docs: fix cross-platform environment variable syntax by @andife in https://github.com/onnx/onnx/pull/8283
* docs: correct Protobuf build version guidance by @andife in https://github.com/onnx/onnx/pull/8286
* docs: refresh community governance docs, add History section by @andife in https://github.com/onnx/onnx/pull/8297
* docs: clarify release and reproducibility guidance by @andife in https://github.com/onnx/onnx/pull/8284
* Update roadmap with new dates and task adjustments by @andife in https://github.com/onnx/onnx/pull/8295
* docs(community): add GitHub Organization Seat Policy by @andife in https://github.com/onnx/onnx/pull/8223
* docs: add llms.txt for AI-agent discoverability by @andife in https://github.com/onnx/onnx/pull/8348
* Precut Version Update for Release 1.23.0 by @sfatimar in https://github.com/onnx/onnx/pull/8368
* ci: add a clang-cl Windows job to catch MSVC-only permissive extensions by @andife in https://github.com/onnx/onnx/pull/8280
* Pin ml_dtypes==0.5.4 in numpy<2.0 CI test jobs by @andife in https://github.com/onnx/onnx/pull/8378
* Improve STFT operator documentation by @Copilot in https://github.com/onnx/onnx/pull/7905
* RFC Proposal for Grouped MatMul operator by @gramalingam in https://github.com/onnx/onnx/pull/8193

### New Contributors

* @jeevan6996 made their first contribution in https://github.com/onnx/onnx/pull/7821
* @devin-lai made their first contribution in https://github.com/onnx/onnx/pull/8009
* @MuhammedHussein17 made their first contribution in https://github.com/onnx/onnx/pull/8062
* @fengjikui made their first contribution in https://github.com/onnx/onnx/pull/8065
* @Ankita7033 made their first contribution in https://github.com/onnx/onnx/pull/8099
* @enpasos made their first contribution in https://github.com/onnx/onnx/pull/8103
* @FuZoe made their first contribution in https://github.com/onnx/onnx/pull/8108
* @DarkBall123 made their first contribution in https://github.com/onnx/onnx/pull/8180
* @napronald made their first contribution in https://github.com/onnx/onnx/pull/8182
* @metalmancode made their first contribution in https://github.com/onnx/onnx/pull/8192
* @pctablet505 made their first contribution in https://github.com/onnx/onnx/pull/8197
* @nightcityblade made their first contribution in https://github.com/onnx/onnx/pull/8206
* @uditjainstjis made their first contribution in https://github.com/onnx/onnx/pull/8212
* @rvandermeulen made their first contribution in https://github.com/onnx/onnx/pull/8220
* @loonister1 made their first contribution in https://github.com/onnx/onnx/pull/8230
* @kiwigitops made their first contribution in https://github.com/onnx/onnx/pull/8298
* @arcz made their first contribution in https://github.com/onnx/onnx/pull/8305
* @OllieinCanada made their first contribution in https://github.com/onnx/onnx/pull/8308
* @BW-SK made their first contribution in https://github.com/onnx/onnx/pull/8335
* @pujitha24 made their first contribution in https://github.com/onnx/onnx/pull/8361

## Partner Repo issues:
* https://github.com/microsoft/onnxruntime/issues/32390 — onnxruntime issue
* https://github.com/pytorch/pytorch/issues/195729 — PyTorch issue
* https://github.com/onnx/tensorflow-onnx/issues/2499 - Tensorflow-onnx
* https://github.com/onnx/onnx-tensorrt/issues/1062 - onnx-tensorrt
* https://github.com/onnx/sklearn-onnx/issues/1265 - sklearn-onnx
* https://github.com/microsoft/onnxconverter-common/issues/336 - onnxconverter-common
* https://github.com/onnx/onnxmltools/issues/799 - onnxmltools
* https://github.com/Quantco/spox/issues/325 - spox
* https://github.com/conda-forge/onnx-feedstock/issues/156 - onnx-feedstock
* https://github.com/openvinotoolkit/openvino/issues/37860 - OpenVINO Toolkit
