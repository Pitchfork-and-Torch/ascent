# Install ASCENT

**SPEC:** 1.0.0-rc1 · **Nexus:** 4.0.1 Delay Hull · **ascent-wire:** 2.2.1 · MIT

## Python (`ascent-wire`)

### Recommended: PyPI

```bash
pip install ascent-wire
ascent self-test
ascent encode --header --role guide "Hello, Universe."
```

Project: https://pypi.org/project/ascent-wire/

Optional deep-space RS support:

```bash
pip install "ascent-wire[deep-space]"
# or: pip install reedsolo
```

### GitHub Release wheel / git

```bash
# Last published release wheel. This tree is 2.2.1.
pip install ascent_wire-2.2.0-py3-none-any.whl

# Nexus tag v4.0.1 shipped package 2.2.0.
pip install "git+https://github.com/Pitchfork-and-Torch/ascent.git@v4.0.1"
```

### Editable clone

```bash
git clone https://github.com/Pitchfork-and-Torch/ascent.git
cd ascent
pip install -e ".[deep-space]"
python -m ascent self-test
```

### Import

```python
from ascent import encode_text, decode_stream, hello_universe_bytes
print(hello_universe_bytes().hex()[:32])
```

## JavaScript (`ascent-wire` on npm)

```bash
npm install ascent-wire
```

```js
const { AscentCodec, AscentRS, AscentDLab } = require("ascent-wire");
const wire = AscentCodec.encodeText("Hello, Universe.\n", {
  header: true,
  roleName: "guide",
  nonAscii: "v",
});
console.log(AscentCodec.hexOf(wire));
```

https://www.npmjs.com/package/ascent-wire

Monorepo path (same sources): `packages/ascent-js`  
Live lab: https://ascent.jonbailey.xyz/

## Golden lock

```bash
# bash. On Windows cmd: set PYTHONPATH=ref first.
PYTHONPATH=ref python tests/test_ascent_codec.py
node tests/run_js_lock.js
```

## Registries

| Registry | Status |
|----------|--------|
| **PyPI** `ascent-wire` | **2.2.1** in this tree (index updates on release; 2.2.0 stays installable) |
| **npm** `ascent-wire` | **2.2.1** in this tree (index updates on release; 2.2.0 stays installable) |
| GitHub Releases | Wheel + sdist also attached |
| Trusted Publishing | `.github/workflows/publish-pypi.yml` (OIDC on release) |

Re-publish helper: `scripts/publish-packages.ps1`

### Future releases (no Desktop tokens)

If PyPI Trusted Publisher is linked to this repo:

1. Bump `version` in `pyproject.toml`
2. `git tag` + `gh release create`
3. Workflow `publish-pypi` uploads to PyPI via OIDC

Configure on pypi.org: Project → Settings → Trusted publishers  
Owner `Pitchfork-and-Torch`, repo `ascent`, workflow `publish-pypi.yml`, environment `pypi`.
