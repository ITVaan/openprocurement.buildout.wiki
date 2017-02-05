# How it works

Buildout it`s like [virtualenv](https://virtualenv.pypa.io/en/stable/) but more powerful. With buildout.cfg you can create flexible environment.

### For build

1. `python bootstrap.py` — download setuptools and create bin/buildout

2. `./bin/buildout -N` — try find file buildout.cfg and build environment.

After this all config will be in `etc/*`

Common settings you can find in development.cfg.



