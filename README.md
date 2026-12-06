# loafersguide.github.io

Web-readable version of Carolyn Dougherty's *A Loafer's Guide to the U.C.
Berkeley Campus,* written between 1987 and 1994. The University used to host a
partial PDF copy on its facilities website, but eventually misplaced those
files.[^1]

[^1]: The original fragmentary PDFs from the Facilities site are collected
    [here](https://lukasschwab.me/blog/img/hearst-hall/loafers-guide-complete.pdf).

The *Guide* is published here with minor corrections and a new introduction by
the author (2020). It retains its original references --- changes to the campus
(buildings demolished, buildings renamed) may not be reflected.

See [Releases](https://github.com/loafersguide/loafersguide.github.io/releases)
for .epub builds.

## Build and preview

Requires Python 3.12+ and Pandoc 3.1.3+.

```sh
python3 build.py
python3 tests/check_site.py
```

`python3 build.py epub` creates a reflowable EPUB 3 at
`proofs/loafers-guide.epub`.

Validate it with `epubcheck proofs/loafers-guide.epub`.

