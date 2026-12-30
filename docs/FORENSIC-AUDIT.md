> Historical record from an earlier revision. Its test paths, dependencies and results belong to that revision. See the [current reference and test scope](reference/COVERAGE.md).

# Review of 1.0.12

The timer now respects the first sunrise after an unavailable polar interval, even with seconds on.

The [baseline](https://github.com/Infiltrator-Projects/Clock-Babylonian-Hours/tree/9c83ecd38e78f08eed4637e894a549cf4553c7bf) module has SHA-256 `de4abce425fab4ac7f97091d25c7c6c53bdad67aea06876b8ec04567d5a8a785`. Its portable Debian archive has SHA-256 `84a37f595c7181bf974600277ed5a09aea0ffad3ecb325de7bb1cb73773ba1a0`.

The [regression suite](../tests/clock-contract.cpp) exercises the provider and the public loader. The reference implementation is separate from the production headers. These tests establish agreement with the stated clock model. They do not measure the accuracy of real-world observations.
