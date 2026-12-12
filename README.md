# Awesome Python to Rust [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools and resources for moving performance-critical Python code to Rust: finding what to port, building the extension, passing data across the boundary, and proving the port is correct and faster.

Only established, actively maintained projects are listed. See [CONTRIBUTING.md](CONTRIBUTING.md) for the criteria.

## Contents

- [Find what to port](#find-what-to-port)
- [Bindings and build tools](#bindings-and-build-tools)
- [Interop helpers](#interop-helpers)
- [Verify and benchmark the port](#verify-and-benchmark-the-port)
- [Learn from real projects](#learn-from-real-projects)
- [Guides](#guides)
- [Articles](#articles)

## Find what to port

Measure before rewriting: most programs spend their time in a few functions.

- [py-spy](https://github.com/benfred/py-spy) - Sampling profiler for running Python programs, written in Rust; attaches without code changes.
- [Scalene](https://github.com/plasma-umass/scalene) - CPU, GPU and memory profiler for Python that separates time spent in Python from time spent in native code.

## Bindings and build tools

- [maturin](https://github.com/PyO3/maturin) - Builds and publishes Rust crates with PyO3, cffi or UniFFI bindings, and Rust binaries, as Python packages.
- [maturin-action](https://github.com/PyO3/maturin-action) - GitHub Action that runs maturin, with built-in support for cross-compiling wheels.
- [PyO3](https://github.com/PyO3/pyo3) - Rust bindings for the Python interpreter, used to write native Python extension modules in Rust.
- [setuptools-rust](https://github.com/PyO3/setuptools-rust) - Setuptools plugin for building Rust extensions in existing setuptools projects.
- [UniFFI](https://github.com/mozilla/uniffi-rs) - Generates bindings for several languages, including Python, from one Rust interface definition.

## Interop helpers

- [pyo3-async-runtimes](https://github.com/PyO3/pyo3-async-runtimes) - Bridges between Python's asyncio and Rust async runtimes such as Tokio.
- [pyo3-stub-gen](https://github.com/Jij-Inc/pyo3-stub-gen) - Generates `.pyi` type stub files for PyO3 modules, so type checkers and editors understand them.
- [pythonize](https://github.com/davidhewitt/pythonize) - Serde serializer and deserializer between Rust values and Python objects.
- [rust-numpy](https://github.com/PyO3/rust-numpy) - PyO3 bindings to the NumPy C API for passing arrays between Python and Rust.

## Verify and benchmark the port

- [Hypothesis](https://github.com/HypothesisWorks/hypothesis) - Property-based testing library; useful for comparing a port against the original on generated inputs.
- [pyperf](https://github.com/psf/pyperf) - Python Software Foundation toolkit for writing and running reliable benchmarks.
- [pytest-benchmark](https://github.com/ionelmc/pytest-benchmark) - pytest fixture for benchmarking code and comparing runs.
- [rustparity](https://github.com/CoshkaX/rustparity) - Checks that a Rust (PyO3) port returns the same results as its Python reference on generated inputs, and measures the speedup across input sizes.

## Learn from real projects

Widely used Python packages whose core is written in Rust. Their source shows how large projects structure an extension, build wheels and handle errors.

- [cryptography](https://github.com/pyca/cryptography) - Cryptographic recipes and primitives for Python, with parts implemented in Rust.
- [orjson](https://github.com/ijl/orjson) - JSON library for Python implemented in Rust.
- [Polars](https://github.com/pola-rs/polars) - DataFrame library with a Rust query engine and a Python API.
- [Ruff](https://github.com/astral-sh/ruff) - Python linter and formatter written in Rust and distributed on PyPI as a binary.
- [tokenizers](https://github.com/huggingface/tokenizers) - Hugging Face tokenizer library written in Rust with Python bindings.

## Guides

- [maturin User Guide](https://www.maturin.rs) - Official guide to building, testing and publishing Rust-based Python packages.
- [PyO3 User Guide](https://pyo3.rs) - Official guide to writing Python extensions in Rust, from first module to performance and FFI details.
- [The Rust Programming Language](https://doc.rust-lang.org/book/) - The official book for learning Rust.

## Articles

- [Making Python 100x faster with less than 100 lines of Rust](https://ohadravid.github.io/posts/2023-03-rusty-python/) - Walkthrough of profiling a slow NumPy-based function and porting it to Rust with PyO3.

## Contributing

Suggestions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this list.
