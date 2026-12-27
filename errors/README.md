# Error Catalog — tellmesh/uri2pact

Consumer error catalog required by `wellmanifest/logs`, derived from `uri2pact/core.py`, `uri2pact/capabilities.py`, `uri2pact/flows.py`, and `uri2pact/scenarios.py`.

## Runtime Exceptions

| Message / Exception | Source | Summary |
| --- | --- | --- |
| `Not a markpact registry URI or markdown file` | `uri2pact/core.py` | Input reference is neither a supported markpact URI nor a markdown path. |
| `markpact README not found` | `uri2pact/core.py` | Resolved markpact README file does not exist. |
| `No markpact:capability blocks found` | `uri2pact/capabilities.py` | README lacks any `markpact:capability` block or requested `#fragment`. |
| `No markpact:flow blocks found` | `uri2pact/flows.py` | README lacks any `markpact:flow` block or requested `#fragment`. |
| `No markpact:scenario block matching` | `uri2pact/scenarios.py` | Requested `markpact:scenario` `#fragment` was not found in README. |
