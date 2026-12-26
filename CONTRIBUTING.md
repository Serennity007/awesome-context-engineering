# Contributing

One tool, method or guide per pull request. State which context problem it solves (compression, persistence, indexing, planning or evaluation), supported coding agents, and one limitation. Link the canonical public repository. Edit `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

`README.md` and `README.zh-CN.md` are generated; do not edit them by hand. Pure prompt-dump collections and tools without a clear context-engineering mechanism are out of scope.
