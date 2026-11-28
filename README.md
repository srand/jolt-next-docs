# Jolt documentation

User documentation for Jolt, a build tool whose recipes are written in a
domain-specific language and whose every step is a job that can run on a
build cluster. The pages are Markdown under `docs/`, built with MkDocs
(Material theme).

Build locally:

```sh
pip install -r docs/requirements.txt
mkdocs serve
```

The site is published with GitHub Pages on every push to `master`, and
Read the Docs can build it from `.readthedocs.yaml`.

The documentation is licensed under the GNU General Public License v3
(LICENSE), the same as Jolt.
