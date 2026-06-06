**Home.md**
```markdown
# Crucible Proxychecker Wiki

Welcome to the official wiki for **crucible-proxychecker** — a fast, multi-source proxy scraper and validator.

## Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install and set up |
| [Quick Start](Quick-Start) | Get running in 60 seconds |
| [Session API](Session-API) | Full Session class reference |
| [CLI Reference](CLI-Reference) | All command-line flags |
| [Export Formats](Export-Formats) | Clash, v2ray, Shadowsocks export |
| [Configuration](Configuration) | Config file, env vars |
| [Examples](Examples) | Real-world usage examples |
| [FAQ](FAQ) | Common questions |
| [Changelog](Changelog) | Version history |

## Quick Example

```python
from crucible_proxy import Session

proxies = Session(types=["socks5"], elite=True, max_latency=1000).to_list()
print(proxies)
```

## Links

- [PyPI](https://pypi.org/project/crucible-proxychecker/)
- [GitHub](https://github.com/cruciblelab/Crucible-proxychecker)
- [Issues](https://github.com/cruciblelab/Crucible-proxychecker/issues)
```

---

**Installation.md**
```markdown
# Installation

## Requirements

- Python ≥ 3.10
- `requests[socks]` and `colorama` (installed automatically)

## Install from PyPI

```bash
pip install crucible-proxychecker
```

## With TOML config support (Python 3.10)

```bash
pip install "crucible-proxychecker[toml]"
```

## Install from source

```bash
git clone https://github.com/cruciblelab/Crucible-proxychecker
cd Crucible-proxychecker
pip install -e ".[dev,toml]"
```

## Verify

```python
import crucible_proxy
print(crucible_proxy.__version__)
```
```

---

**Quick-Start.md**
```markdown
# Quick Start

## Session API

```python
from crucible_proxy import Session

proxies = Session(types=["http", "socks5"], elite=True).to_list()
print(proxies)
# ['1.2.3.4:8080', '5.6.7.8:1080', ...]
```

## CLI

```bash
crucible-proxy --all
crucible-proxy --type socks5
crucible-proxy --type http --output-format json
```

## Library

```python
from crucible_proxy import fetch_proxies, check_all, ProxyType

proxies = fetch_proxies(ProxyType.SOCKS5)
for result in check_all(proxies):
    if result.alive:
        print(result.proxy, result.latency_ms, result.country)
```
```

---

**Session-API.md**
```markdown
# Session API

## Construction

```python
from crucible_proxy import Session

s = Session(types=["http", "socks5"], elite=True, max_latency=1000)
s = Session.from_dict({"types": ["socks5"], "workers": 300})
s = Session.from_json("config.json")
```

## Parameters

### Source / Network

| Parameter | Default | Description |
|-----------|---------|-------------|
| `types` | all | `http`, `https`, `socks4`, `socks5` |
| `workers` | 200 | Concurrent threads |
| `timeout` | 8 | Per-request timeout (seconds) |
| `verify_twice` | False | Second-pass confirmation |
| `source_timeout` | 20 | Timeout per source URL |
| `max_sources` | None | Max sources per type |
| `source_file` | None | Local proxy list file |
| `extra_sources` | {} | Extra URLs per type |
| `exclude_sources` | [] | Source hosts to skip |

### Filters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `elite` | False | ELITE only |
| `anonymous` | False | ELITE + ANONYMOUS |
| `max_latency` | None | Max latency (ms) |
| `min_latency` | None | Min latency (ms) |
| `min_score` | None | Min quality score (0–100) |
| `countries` | None | Allowed country codes |
| `exclude_countries` | None | Blocked country codes |
| `cities` | None | City name substrings |
| `exclude_asn` | None | ASN substrings to block |
| `ports` | None | Allowed ports |
| `exclude_ports` | None | Blocked ports |

### Output

| Parameter | Default | Description |
|-----------|---------|-------------|
| `save` | True | Write result files |
| `output_format` | `txt` | `txt`, `json`, `csv` |
| `output_dir` | `./proxies` | Output directory |
| `use_cache` | True | Enable ProxyCache |

### Callbacks

| Parameter | Description |
|-----------|-------------|
| `on_result` | Called for every checked proxy |
| `on_alive` | Called only for live proxies |
| `on_progress` | Called with `(checked, total)` |

## Methods

```python
# Run
s.run()                  # → dict[str, list[CheckResult]]
s.run_with_stats()       # → dict with results + source health

# Shortcuts
s.live_only()            # → list[CheckResult]
s.to_list()              # → list[str] "host:port"
s.best(n=10)             # → top n by score
s.fastest(n=10)          # → n lowest-latency

# Async
await s.run_async()
await s.live_only_async()

# Export
s.export("clash",        "proxies.yaml")
s.export("v2ray",        "proxies.json")
s.export("shadowsocks",  "proxies.txt")
s.export("txt",          "proxies.txt")

# Config
s.to_dict()
s.save_config("cfg.json")
```

```

---

**CLI-Reference.md**
```markdown
# CLI Reference

```bash
crucible-proxy --type http
crucible-proxy --all
crucible-proxy --type socks5 --output-format json --output-dir ./proxies
crucible-proxy --type http --workers 400 --timeout 5
crucible-proxy --generate-config > crucible_proxy.toml
```

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--type TYPE` | — | `http`, `https`, `socks4`, `socks5` |
| `--all` | — | Check all four types |
| `--workers N` | 200 | Concurrent threads |
| `--timeout SEC` | 8 | Per-request timeout |
| `--retries N` | 2 | Retries before marking dead |
| `--verify-twice` | false | Second-pass confirmation |
| `--output-format FMT` | txt | `txt`, `json`, `csv` |
| `--output-dir DIR` | `./output` | Result directory |
| `--no-color` | false | Disable ANSI colors |
| `--log-level LEVEL` | WARNING | `DEBUG` `INFO` `WARNING` `ERROR` |
| `--log-file PATH` | — | Write logs to file |
| `--debug-report` | false | Write JSON debug report |
| `--generate-config` | — | Print TOML template |

## Environment variables

```bash
export CRUCIBLE_WORKERS=400
export CRUCIBLE_TIMEOUT=5
export CRUCIBLE_OUTPUT_FORMAT=json
export CRUCIBLE_ANONYMITY_CHECK_URL=http://my-server/headers
```
```

---

**Export-Formats.md**
```markdown
# Export Formats

```python
from crucible_proxy import Session

s = Session(types=["socks5"], elite=True)
s.run()

s.export("clash",       "proxies.yaml")
s.export("v2ray",       "proxies.json")
s.export("shadowsocks", "proxies.txt")
s.export("txt",         "proxies.txt")

# Get string without saving
content = s.export("clash")
```

## Clash YAML
```yaml
proxies:
  - name: "socks5-1.2.3.4-1080"
    type: socks5
    server: 1.2.3.4
    port: 1080
```

## v2ray JSON
```json
{
  "outbounds": [
    {
      "protocol": "socks",
      "settings": {"servers": [{"address": "1.2.3.4", "port": 1080}]},
      "tag": "socks5-1.2.3.4-1080"
    }
  ]
}
```

## Shadowsocks
```
socks5://1.2.3.4:1080
http://5.6.7.8:8080
```
```

---

**Configuration.md**
```markdown
# Configuration

Priority: **CLI flags → env vars → config file → defaults**

## Generate config file

```bash
crucible-proxy --generate-config > crucible_proxy.toml
```

File locations (first found wins):
1. `./crucible_proxy.toml`
2. `~/.config/crucible_proxy/config.toml`
3. `~/.crucible_proxy.toml`

## Example

```toml
timeout      = 8
workers      = 200
verify_twice = true
output_dir    = "./proxies"
output_format = "txt"
log_level    = "WARNING"
anonymity_check_url = "http://httpbin.org/headers"
```

## Full reference

| Key | Env var | Default | Description |
|-----|---------|---------|-------------|
| `timeout` | `CRUCIBLE_TIMEOUT` | 8 | Timeout (seconds) |
| `workers` | `CRUCIBLE_WORKERS` | 200 | Threads |
| `retries` | `CRUCIBLE_RETRIES` | 2 | Retries |
| `verify_twice` | `CRUCIBLE_VERIFY_TWICE` | true | Double check |
| `anonymity_check_url` | `CRUCIBLE_ANONYMITY_CHECK_URL` | httpbin | Headers endpoint |
| `output_dir` | `CRUCIBLE_OUTPUT_DIR` | `./output` | Output dir |
| `output_format` | `CRUCIBLE_OUTPUT_FORMAT` | txt | Format |
| `no_color` | `CRUCIBLE_NO_COLOR` | false | Disable colors |
| `log_level` | `CRUCIBLE_LOG_LEVEL` | WARNING | Log level |
| `debug_report` | `CRUCIBLE_DEBUG_REPORT` | false | Debug JSON |

```

---

**Examples.md**
```markdown
# Examples

## Minimal

```python
from crucible_proxy import Session

proxies = Session(types=["socks5"], elite=True).to_list()
```

## With filters

```python
s = Session(
    types       = ["http", "socks5"],
    elite       = True,
    max_latency = 1000,
    countries   = ["US", "DE", "GB"],
    min_score   = 70,
)
results = s.run()
```

## Callbacks

```python
Session(
    types    = ["http"],
    on_alive = lambda r: print(f"LIVE {r.proxy} {r.country} {r.latency_ms}ms"),
).run()
```

## Async

```python
import asyncio
from crucible_proxy import Session

async def main():
    live = await Session(types=["socks5"], elite=True).live_only_async()
    print(len(live), "proxies")

asyncio.run(main())
```

## Rotating pool

```python
import itertools, requests
from crucible_proxy import Session

pool = itertools.cycle(Session(types=["http"], elite=True).live_only())

def next_proxy():
    return next(pool).proxy.as_requests_dict()

resp = requests.get("https://httpbin.org/ip", proxies=next_proxy())
```

## Source health

```python
report = Session(types=["http"]).run_with_stats()
for s in report["http"]["source_stats"]:
    print(s.domain, s.proxies_found, s.elapsed_s)
```
```

---

**FAQ.md**
```markdown
# FAQ

**Why are most proxies dead?**
Free proxies have a very short lifespan. Run regularly for fresh results. Use `verify_twice=True` for higher accuracy.

**What is elite anonymity?**

| Level | Meaning |
|-------|---------|
| Elite | No proxy headers — destination can't detect proxy |
| Anonymous | Headers present but real IP hidden |
| Transparent | Real IP visible in forwarding headers |
| Unknown | Anonymity check endpoint unreachable |

**Why are some proxies "unknown"?**
The anonymity check endpoint was unreachable through that proxy. The library tries 5 fallback endpoints automatically.

**How do I use my own anonymity check server?**
```bash
export CRUCIBLE_ANONYMITY_CHECK_URL=http://my-server/headers
```

**How do I speed things up?**
```python
Session(workers=400, timeout=4, verify_twice=False)
```

**How do I limit sources?**
```python
Session(max_sources=3, source_timeout=10)
```

**Does it work on Windows?**
Yes, all dependencies are cross-platform.

**Can I use it in async code?**
```python
results = await Session(types=["http"]).run_async()
```
```

---

**Changelog.md**
```markdown
# Changelog

## v7.4.0
- Session shortcuts: `live_only()`, `to_list()`, `best()`, `fastest()`
- Callbacks: `on_result`, `on_alive`, `on_progress`
- Async: `run_async()`, `live_only_async()`
- Export: Clash, v2ray, Shadowsocks, txt
- Geo filters: `cities`, `exclude_asn`
- `CheckResult` now has `city`, `asn`, `isp` fields

## v7.3.0
- `Session` high-level API
- `from_dict()`, `from_json()`, `save_config()`

## v7.2.0
- `ProxyCache` thread-safe cache
- Coverage badge

## v7.1.0
- `fetch_proxies_with_stats()` + `SourceStats`
- Multi-endpoint anonymity detection

## v7.0.1
- Fixed `IndexError` in `parse_line`

## v7.0.0
- Unified config system
- JSON/CSV output
- Debug report
- 67 proxy sources
- PyPI OIDC publishing
```