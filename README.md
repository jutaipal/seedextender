# seedextender

Extends seed k-mers beyond what can be counted in memory, by counting the k-mers that contain a seed and
keeping the local maximum of the extended k-mer graph.

    seedextender background.seq signal.seq local_max_table [max_extension] [min count for print] \
                 [length_diff_cutoff] [r]

Options (anywhere on the command line):

    -noshard      compare raw counts, as before v1.1
    -nomt         no multiple-testing widening of the gate
    -z=N          gate in standard deviations (default 4.0)
    -lambda=X     signal / background scale (default: counted ACGT bases of the two files)

## The shard extension (default since v1.1)

The old rule accepted an extension when its count beat a fixed fraction of the seed's count
(`length_diff_cutoff`, 0.35 by default). That fraction is a different test at every count depth, and it says
nothing about how much of the count the seed already explains: a seed present N times puts N/4 copies of each
one-base extension into the data by chance alone.

The shard scores each k-mer in the graph by what it adds over the seed:

    excess(k) = smoothed signal(k) - lambda x smoothed background(k)
    score(k)  = excess(k) - E0 x 0.25^a

where `a` is the number of bases added, `E0` the seed's own excess and `lambda` the signal/background scale
taken from the counted bases of the two files. The extension is accepted only when it beats the seed by more
than sampling noise,

    score(k) > z x sqrt(signal + lambda^2 background + 1)

with `z` widened for the 4^a k-mers tested at that length, `z -> sqrt(z^2 + 2 a ln 4)`. Subtraction rather
than division matters here: in perfectly measured data the local maximum is the same either way, but division
is far more sensitive to sampling noise, and noise is high dimensional while the signal is not.

This is the same arithmetic as motifscan 1.3.0+ (`src/extend.c`), where it raised matched database motifs from
36 to 40 across four datasets and removed all 14 seed jumps. On the Sahu promoter data the two programs now
agree: for the top four seeds neither extends them, and `CATGnnnnnnCATG -> CATGTnnnnACATG` is found by both.

## Local maximum table

The table is the `Localmax` lines of `localmax-motif`, whose columns are kmer, gap, position, background,
signal. v1.1 fixes the reader, which took the gap position as the background count and the background count as
the signal count, so every candidate was compared against the wrong number.
