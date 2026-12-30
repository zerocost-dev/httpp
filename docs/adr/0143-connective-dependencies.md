# ADR-0143: liburlparser and Mbed TLS are connective dependencies

- **Status:** accepted
- **Source:** `[tool.connective]` in `pyproject.toml`, `connective.lock`, `cmake/vendor/connective/`, `CMakeLists.txt`

## Context

Both were git submodules with their build settings written out in `CMakeLists.txt`, including the Mbed TLS source generation and
a configuration header that [mbedtls-python](https://github.com/MohammadRaziei/mbedtls-python) also carries.

## Decision

- Both are declared as connective dependencies with the `fetch` provider only, pinned by `connective.lock`.
- Mbed TLS comes through mbedtls-python: static, not installed. Its `cmake/mbedtls_config.h` replaces `httpp_mbedtls_config.h`;
  `src/core/mbedtls_threading.cpp` stays here, because mbedtls-python does not register the alt layer in the library.
- `asio` stays a submodule: it has no CMake target.
- The version is still in `include/httpp.h`; `connective.metadata` reads it, and `connective version` replaces `version.py`.
- CMake 3.26 is the minimum, because mbedtls-python asks for it.

## Consequences

- A source build (git clone or sdist) needs git and the network at configure time; the sources are no longer in the sdist.
- The thread safety settings of Mbed TLS (ADR-0010) are now changed in mbedtls-python.
