# rules_py Community

Community home for ecosystem tools, extensions, and companion packages built around [aspect-build/rules_py](https://github.com/aspect-build/rules_py).

## Architecture Philosophy

`rules_py` is designed as a lean, fast Python core with replaceable Bazel toolchains and extension points. Rather than turning the base ruleset into a monolith, the core provides minimal plumbing and clean contracts so the community can build, swap, and iterate on specialized tooling independently.

## Replaceable Toolchains and Extension Points

Teams and community projects can plug into `rules_py` without modifying the core ruleset:

| Extension Point | Default in `rules_py` | What You Can Build |
| :--- | :--- | :--- |
| **Python runtime & C headers** (`@bazel_tools//tools/python:toolchain_type`, `@rules_py//py:py_cc_toolchain_type`) | `python-build-standalone` via `python_interpreters` (including free-threaded builds and stdlib exclusions) | Custom CPython builds, internal corporate distributions, PyPy, or alternative Python runtimes |
| **Type checker** (`@rules_py//py/private/toolchain:type_checker_toolchain_type`) | Astral `ty` validation action (`--@rules_py//py:type_check`) | Drop-in `pyright`, `basedpyright`, `mypy`, or `pyrefly` toolchains sharing the same `PyInfo` and `type_deps` graph |
| **Wheel processing** (`@rules_py//py/private/experimental:wheel_processor_toolchain_type`, via `@rules_py//py:experimental.bzl`) | Experimental `py_wheel_process` contract (`#1749`) | Standalone wheel-repair modules (`auditwheel`, `delocate`, `delvewheel`), wheel signing, SBOM generation, or binary stripping |
| **Native sdist build tools** (`@rules_py//py/private/toolchain:native_build_toolchain_type`) | Hermetic `rules_cc` + `cc_deps` integration | Hermetic CMake, Meson, Ninja, Rust (`rules_rust` / `rules_rs`), or Fortran sdist builder toolchains |
| **Exec build tools** (`@rules_py//py/private/toolchain:exec_tools_toolchain_type`) | Cross-compilation exec tools for wheel unpacking and site-packages merging | Native/Rust/Go unpackers, site-packages mergers, or distroless-friendly exec helpers |
| **SCIE interpreter archives** (`@rules_py//py/private/toolchain:pbs_archive_toolchain_type`) | `python-build-standalone` archives for `py_pex_binary(scie = "eager")` | Air-gapped mirror providers or custom single-binary Python distributions |
| **OCI container layering** (`@rules_py//py:layer_tier`, `py_layer_tier`, `py_layer_compressor`) | 6-tier shared-wheel layering with gzip/zstd/uncompressed tar | Custom layer grouping (for example, ML/CUDA tiers) and custom compression pipelines |
| **Bytecode compilation** *(in progress, [rules_py#1720](https://github.com/aspect-build/rules_py/pull/1720))* | Built-in `.pyc` compilation (`precompile = "pycache"`) | Persistent bytecode workers, Cython/mypyc compilers, or custom sourceless optimization pipelines |

## Projects

- [`gazelle_rules_py`](https://github.com/rules-py/gazelle_rules_py): Pure-Go Bazel Gazelle language extension for `rules_py`, generating per-file `py_library` and `py_pytest_test` targets for brownfield Python repositories (including `lazy_deps`, `type_deps`, cycle bundles, `mock.patch` references, and data files).

## Focus

- Making Bazel adoption practical for real-world Python repositories (Django, Flask, FastAPI, pytest, `uv`) without requiring upfront rewrites.
- Keeping `rules_py` lean while enabling modular, composable ecosystem packages around its toolchain contracts.
- Working smoothly alongside the broader Bazel Python ecosystem (`rules_python`, `rules_pycross`, `uv`, and `ty`).
- Open, vendor-neutral community maintainership under the Apache-2.0 license.

## Contributing

Issues, pull requests, and new companion project proposals are welcome across this organization. You can also reach maintainers in the `#python` channel on [Bazel Slack](https://slack.bazel.build/).
