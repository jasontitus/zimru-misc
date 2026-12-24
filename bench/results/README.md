# Head-to-head: zimru + xapianbuilder vs zim-tools 3.8.0 / libzim 9.8.2

Raw output from a benchmark run on 2026-08-21. **Partial — the two largest
archives (Thai 1.3 GB, Chinese 3.1 GB) were still running when this was
written.** The files here are the harnesses' verbatim stdout, kept so the
numbers quoted anywhere else can be traced back to a run.

## Upstream under test

| component | version | source |
|---|---|---|
| zim-tools | 3.8.0 | `download.openzim.org/release/zim-tools/zim-tools_linux-x86_64-3.8.0.tar.gz` |
| libzim | 9.8.2 | bundled in the above; headers + `.so` from `libzim_linux-x86_64-9.8.2.tar.gz` |

Previous runs in this repo were against zim-tools 3.6.0 / libzim 9.3.0–9.7.0.
Numbers are not comparable across that boundary: 3.8.0 changed zimcheck's
report format and added an `M/Counter` regex check that most published
archives fail.

## Corpus

Twelve Wikipedia archives, 13 MB – 3.1 GB, chosen to cover scripts with
different tokenisation behaviour rather than just different sizes: CJK
(zh, ja, ko, yue — n-gram segmentation), abugida (hi, ta), RTL (ar, he),
no-word-spacing (th), Cyrillic (ba), Latin (en).

## Methodology

- **Matched compression.** Upstream's `zimrecreate` exposes no compression
  knobs and uses libzim's default (zstd 19), so zimru is driven at
  `--compression zstd --compression-level 19`. Comparing against zimru's
  own default (zstd 3) measures preset choice, not implementation.
- **ABBA ordering.** Each pair runs zimru, upstream, upstream, zimru, and
  each tool keeps its best. Before every run the previous output is
  removed, the source is re-read into page cache, and the previous run's
  writes are synced. See `creation-a-first-superseded.txt` for what this
  replaced and why.
- **Like-for-like index building.** Both modes produce the same entry set:
  `index` builds fulltext + title on both sides, `noft` passes `-j` to
  both, which drops the fulltext index and keeps the title index.
- **Every output is verified, not just timed.** `CHECK ==src` means
  upstream `zimcheck -A` found no error class in our output that the
  source did not already have. `SEARCH == OK` means upstream `zimsearch`
  returned the same top hit from the xapianbuilder-built index as from
  libzim's original.

## Two corrections made during the run

Both inflated zimru's numbers, and both are worth stating plainly because
the uncorrected figures circulated before they were caught.

1. **Ordering bias.** The harness ran zimru first, then upstream, warming
   the source once before the pair. zimru's output writes — up to a
   gigabyte — evicted the warmed source, so upstream re-read from disk
   what zimru got from cache. Worth a few percent, in zimru's favour, on
   exactly the comparison the benchmark exists to make. Fixed by the ABBA
   scheme above; the superseded numbers are kept for comparison.

2. **`-j` meant different things to the two tools.** Upstream's
   `--withoutFTIndex` drops only the fulltext index and still builds
   `X/title/xapian`; zimru's dropped both. The "noindex" mode therefore
   compared an archive with a title index against one without, and
   reported the missing index as a compression win — **-42.4% on Korean,
   where the honest figure is -4.7%**. Fixed in zimru (`-j` now matches
   upstream, `--without-indexes` drops both).

## What the corrected numbers say

zimru is faster on every row measured so far, by 1.15×–1.84×. The margin
tracks how much indexing the archive needs: widest on CJK (1.45×–1.84×),
narrowest on `en_100` (1.15×), which is mostly media with a 3.2 MB index.

Output sizes land within ±5%. Where zimru is smaller it is the *index*
that is smaller, not the content compression — content clusters agree
within 0.2%, which is what should happen when both tools run zstd 19 over
identical bytes.

Indic archives are disproportionately expensive on **both** sides — Tamil
takes 91 s for 134 MB against English's 9 s for 318 MB — which is a
property of the shared Xapian accent/stemming pipeline, not of either
writer.

## Content equivalence

`zimru/bench/content-verify.sh` diffs per-entry content manifests between
the source, zimru's recreate and upstream's, reading every entry through
**real libzim** (`../zim-manifest`) rather than through zimru's own reader.

| archive | entries | identical | changed | missing | extra |
|---|---|---|---|---|---|
| `wikipedia_zh_chemistry_mini` | 12 692 | 12 692 | 0 | 0 | 0 |
| `wikipedia_ko_top_mini` | 252 234 | 252 234 | 0 | 0 | 0 |

Both writers, both archives. The Korean file is the one where
`zimdump dump`-based verification silently fails: it contains entries
named `%` and `$`, and upstream zimdump aborts on them after 24 of
252 234 entries while still exiting 0.

## Files

| file | contents |
|---|---|
| `creation-abba-phase1.txt` | corrected creation benchmark, archives up to 318 MB |
| `creation-abba-phase1-runtimes.log` | every individual run time behind those rows |
| `creation-a-first-superseded.txt` | the biased A-first run, kept for comparison |
| `parity-*.log` | `zimru/bench/parity.sh` output, one per archive |
| `toolset-abba-equal-threads.txt` | ABBA read-side comparison, tool by tool, 3 archives |
| `toolset-abba-equal-threads-runtimes.log` | every individual run time behind those rows |
| `zimcheck-integrity-abba.txt` | `zimcheck -I` before and after two speedups in zimru |
| `toolset-abba.txt` | superseded: the August run, at each tool's default threads |
| `toolset-abba-runtimes.log` | every individual run time behind those rows |

## Read side, tool by tool

`zimru/bench/toolset-bench.sh`, same ABBA scheme, run again on 2026-12-24
with zimru `7a9e998`: 4 CPUs, 4 runs per tool, best of each, archive in page
cache. The table is `toolset-abba-equal-threads.txt`.

**The `zimcheck` figures published here before were wrong as a comparison of
the tools** (8.66× for `-R`, 6.97× for `-A`, 1.16× for `-I`). Each tool ran at
its default number of threads: one for upstream, every CPU for zimru. Both now
get the same number. On the 1.1 GB Bashkir archive:

| case | 1 thread each | 4 threads each |
|---|---|---|
| `zimcheck -C` | 1.00× | 1.01× |
| `zimcheck -I` | **0.45×** | **0.79×** |
| `zimcheck -R` | 1.79× | 5.55× |
| `zimcheck -U` | 3.74× | 6.17× |
| `zimcheck -A` | 2.56× | 3.84× |

Over all three archives, `-A` is 1.49× to 2.56× on one thread and 2.45× to
3.84× on four.

**Upstream wins `zimcheck -I` in that run**, except on the Korean archive with
four threads (1.12×). It does less: it does not decode the clusters, and passes
an archive with a damaged cluster if its checksum was computed after the
damage. zimru has since been changed to compute the MD5 while it decodes them
(`7b9c1d2`), then to decode Zstandard and compute the MD5 faster (`577a95a`).
Speedup over upstream, medians of 4 runs (`zimcheck-integrity-abba.txt`):

| `zimcheck -I` | Bashkir | Korean | Chinese chemistry |
|---|---|---|---|
| 1 thread each, before | 0.44× | 0.64× | 0.46× |
| 1 thread each, now | 0.57× | 0.87× | 0.61× |
| 2 threads each, before | 0.56× | 0.90× | 0.57× |
| 2 threads each, now | 0.94× | 1.32× | 0.82× |
| 4 threads each, before | 0.74× | 1.11× | 0.75× |
| 4 threads each, now | 1.52× | 2.11× | 1.57× |

`zimdump` has no option for threads. Listing uses one in both tools:

| case | Bashkir | Korean | Chinese chemistry |
|---|---|---|---|
| `zimdump info` | 3.80× | 3.60× | 3.60× |
| `zimdump list` | 0.92× | 0.96× | 1.31× |
| `zimdump list --details` | 10.21× | 7.13× | 4.52× |

`info` takes 5 ms against 18 ms, which is mostly the start of the program.

Not to be quoted as a comparison:

- **`zimdump dump`**: 2.15× on Bashkir, but zimru uses every CPU and upstream
  one, and the file system has a large part in it: runs of one tool differed by
  up to 2.58× in August and 1.28× now.
- **`zimbench`**: upstream exits 0 after collecting URL lists without running
  either read phase, so its time covers none of the work.

`zimdump dump --redirect` fails in upstream on the Korean and the Chinese
archive (exit 255). zimru `7a9e998` failed on the Korean one too: it refused
the export because entries such as `0` and `/0` need the same file name. The
row reads ABORT for both.

The Chinese archive is the 2026-09 edition; the 2026-06 one used in August is
no longer published. The August runs are kept for reference: `toolset-abba.txt`
before `zimcheck -I` ran in parallel, `toolset-abba-post-I-fix.txt` after it.
Their `zimcheck` rows are at the default threads.

## Parity

`zimru/bench/parity.sh` runs 12 CLI invocations against each archive with
both binaries and diffs the output. This is a correctness harness, not a
benchmark — no timing is involved. **12/12 on 8 archives** (ar, ba, en,
ja, ko, ta, zh ×2), against 0/12 when first pointed at 3.8.0.
