# jefel

jefel exists because camera model on image metadata kept going wrong in our scripts.

Camera model checks for image metadata (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/jefel/releases)
- [Wiki](https://github.com/tahuq/jefel/wiki)

## The problem

Edge cases drive this project. Example one: resizing tools often drop metadata silently. Example two: metadata can leak location and device details when images are shared.

## Quick start

```sh
python -m jefel sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.

## Setup

```sh
pip install git+https://github.com/tahuq/jefel
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Resizing tools often drop metadata silently. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field. GPS coordinates in EXIF are rationals in degrees, minutes and seconds.

## Example run

```
[WARN] jefel tag=1 resizing tools often drop metadata silently
[WARN] jefel tag=2 metadata can leak location and device details when images ar
[OK] jefel tag=3 EXIF orientation means stored pixels may be rotated relative
[FIXABLE] jefel tag=4 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] jefel tag=5 XMP and IPTC can hold conflicting values for the same field
[FIXABLE] jefel tag=6 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] jefel tag=7 resizing tools often drop metadata silently
[OK] jefel tag=8 metadata can leak location and device details when images ar
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- No release yet.
