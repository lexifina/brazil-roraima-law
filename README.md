# Roraima: law in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Roraima, Brazil, which global-law lists at `brazil/roraima/acts/` (code `BR-RR`).

The text is in Portuguese, exactly as the source prints it.

## What this repository holds

- 2,665 text files in 118 folders (1.4 MB); `corpus.json` records 118 acts.
- Version held: the current text only.

## Source

- Publisher: Assembleia Legislativa do Estado de Roraima.
- Address read: https://al.rr.leg.br/
- Checks made before reading and the legal basis: [SOURCES.md](SOURCES.md).

## Dates

- Each act is one commit, in date order, dated (noon, local time) by the date its own heading gives; the `In-force` and `Enacted` trailers hold that day.
- 24 acts whose heading gives no readable day are in one commit with no In-force date (`Text-as-of: 2026-12-13`, the day the collection was closed).
- The text is the current one as the publisher gave it on 2026-12-13, not the text as enacted on that day.
- Rebuilt on 2026-12-23 from the single commit "as collected 2026-12-13"; the earlier history is kept at `refs/backup/main-pre-rebuild-20261223`.

## Files

- Top level: `LICENSE`, `corpus.json`, `lc/`, `ld/`, `lo/`.
- Example of a text file: `lc/1992/001/art-001.md`.
- Each act is a folder, with one file per article, section or schedule and a `README.md` that carries the heading of the act.
- Each text file starts with front matter (between `---` lines) that gives at least the title, the date and the official address of the act; the text follows as the source prints it.
- `corpus.json` describes the collection (publisher, language, number of acts, version held).

## How it is checked

- 0 of 2,665 text files start with front matter; 0 carry all of `title`, `date`, `kind`, `official_url`, `level`, `jurisdiction`, `unit`, `language`, `status`.
- `corpus.json` records 118 acts; the folder holds 2,665 text files in 118 folders (an act here is a folder of several files).
- The checks are mechanical: counts and the presence of keys. The wording of each act was not compared with the source a second time.

## What "author" means

The author and committer of the commits are the identity of this collection, not a legislator and not the publisher. Who made each act is stated in the act itself.

## Licence and reuse

- Visibility decided for this repository: **public**.
- Basis: statute: Lei 9.610/1998 art. 8 IV.
- Reason: texts of laws, decrees and other official acts are not protected by copyright.
- The statement in full, with the words of the statute or of the publisher: [LICENSE](LICENSE).

## Limits

This is not an official publication. The binding text is the one published by Assembleia Legislativa do Estado de Roraima. Only the acts in this folder are included; notes on coverage are in `corpus.json`.
