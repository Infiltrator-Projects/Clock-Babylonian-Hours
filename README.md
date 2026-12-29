# Renaissance Babylonian Hours Clock

This clock represents the Renaissance European convention of counting equal hours from sunrise. It is distinct from the ancient Mesopotamian beru and ush model.

If the calculated sunrise were 06:20, the reading at 09:35 would be 03:15 BAB-R. At the next calculated sunrise the reading returns to 00:00, not at conventional midnight.

## Version 1.0.13

The timer now respects the first sunrise after an unavailable polar interval, even with seconds on.

This freestanding C++20 module implements the existing version 1 clock interface. It has no dynamic imports, startup constructors or runtime library dependencies. The pinned Common checkout supplies the public interface, test loader and packaging helpers. Neither build requires ICU.

## Build and test

Use a Linux checkout with Git, GNU Make, GCC and G++ with C++20 support, binutils, Bash and dpkg.

```sh
git submodule update --init --recursive
make -j4 check
make -j4 audit-authorities
make -j4 sanitise
```

Use `make deb` for portable amd64 and `make native-deb` for a trained native package. The release workflow tests rewrite branches. Publication runs only on main.

[Illustrated guide](docs/GUIDE.pdf) · [Clock model](docs/MODEL.md) · [Benchmarks](docs/COMPARISON.md) · [Verification](docs/VALIDATION.md) · [Packaging](docs/PACKAGING.md) · [Source history](SOURCE.md)
