# sojik

sojik validates JSON Web Tokens for aud match and reports problems in a stable, sortable format.

Aud match checks for JSON Web Tokens (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

What goes wrong in practice: alg none must be rejected, or anyone can forge a token; and separately, base64url drops padding, so standard base64 decoders may fail.

## Setup

```sh
pip install git+https://github.com/tahuq/sojik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m sojik sample.jwt
```

From code:

```python
from main import run

code = run(["--json", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Checks

- Exp, nbf and iat are seconds since the epoch, not milliseconds.
- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken tokens; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] sojik token=1 alg none must be rejected, or anyone can forge a token
[OK] sojik token=2 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] sojik token=3 exp, nbf and iat are seconds since the epoch, not millisecon
[FIXABLE] sojik token=4 clock skew between issuer and verifier needs a small leeway
[OK] sojik token=5 the payload is only encoded, not encrypted, unless it is a J
[OK] sojik token=6 HS256 and RS256 confusion lets a public key be used as an HM
[FIXABLE] sojik token=7 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- No release yet.
