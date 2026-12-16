# Exponential tail for coverage by larger subcubes

## Original statement

There are constants $K,c>0$ such that for all large $d$, putting $x=nd^{-1/4}$ gives $\sum_{T\ge\lceil Kx\rceil} f(d;T)/f(d)\le\exp(-cx)$.

## Source or original work

Guo, Kuang and Wang give the proof in the cited edition.

## Definitions and assumptions

A subcube of the binary cube fixes some coordinates. Its dimension counts the free coordinates. Put $n=2^{d-1}$. Write $f_D(d)$ for the number of partitions with dimensions in $D$, a single index for one allowed dimension and no index for unrestricted dimensions. Parity means parity of the coordinate sum. In $f(d;T)$, parts of dimension at least three cover exactly $T$ vertices of each parity.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On some problems of subcube partitions

https://arxiv.org/pdf/2612.06977v1

File SHA-256: 7910b2d62731cc1805027b4c153c29045c5f75af0f08e5a6210fd5f400b5b1cb

p. 16, Lemma 6.1

Lemma 6.1 . There is an absolute constant K>0 such that, for T_{0}=\lceil Knd^{-1/4}\rceil , \frac{1}{f(d)}\sum_{T\geq T_{0}}f(d;T)\leq\exp\bigl(-\Omega(nd^{-1/4})\bigr). (6.1)
