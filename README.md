# rdp-blood: a port of the Python library rdp in Blood

rdp-blood is an independent port of part of the Python library [rdp](https://github.com/fhirschmann/rdp) 0.8 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: fewer points for a line that looks the same. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`rdp` with `epsilon`, `algo` and `return_mask`, for lists and NumPy arrays with 2 or 3 numbers per point

**Limits:** No custom distance function and no negative epsilon. With `algo="rec"` it runs the same loop, not a recursion. The original calls NumPy several times for each point, which explains the large gain.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later, with NumPy. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/rdp-blood.git
cd rdp-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("rdp")
```

## Tests

3 tests in Blood, and 623 cases with the same result as the original. The port refused 6 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 1,000 points in a list, epsilon 1 | 320 | 0.349 | 918 times faster |
| 1,000 points in a NumPy array | 322 | 0.0864 | 3,726 times faster |
| 5 points | 0.192 | 0.00767 | 25 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can rdp-blood replace the Python library rdp?

Only for the part it covers: `rdp` with `epsilon`, `algo` and `return_mask`, for lists and NumPy arrays with 2 or 3 numbers per point. No custom distance function and no negative epsilon. With `algo="rec"` it runs the same loop, not a recursion. The original calls NumPy several times for each point, which explains the large gain. For input it does not cover it stops with an error. You build it yourself, and importing rdp still loads the original.

### Is rdp-blood faster than rdp?

In the main task (1,000 points in a list, epsilon 1) this project measured 320 ms for the original and 0.349 ms for the Blood version, which is 918 times faster. No measured task was slower.

### Does rdp-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
