# The orientable genera of cycle complements from three to twenty-five vertices

## Original statement

For $n\ge3$, let $G_n$ be the simple graph on the residues modulo $n$ where two distinct vertices are adjacent if and only if their difference is neither $1$ nor $-1$ modulo $n$. Thus $G_n$ is obtained by deleting a Hamiltonian cycle from $K_n$. Let $a(n)$ be the least genus of a closed connected orientable surface in which $G_n$ embeds without crossings. The values of $a(3),\ldots,a(25)$ in order are

$(0,0,0,0,1,1,1,3,3,4,6,7)$

$(9,11,13,15,17,20,22,25,28,31,35)$.

## Source or original work

Eric W. Weisstein recorded the table through order twenty-five. The Open Math Agents work of xor2k and AlbertYe2, with the Euler bound in romechenko’s reduction, covers all eighteen entries from eight through twenty-five. These results do not cover the first five entries. The first two graphs are disconnected.

## Definitions and assumptions

Only simple undirected graphs are used. The order is the number of cycle vertices. Genus $0$ means an embedding in the sphere.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

The orientable genus of the complement of a cycle

https://raw.githubusercontent.com/oeis/oeisdata/40ecb6c02197ffb0e02d362bfb872bcc77d8399b/seq/A394/A394083.seq

Paper 6b2b0a145291bc5a93a92f0e / 5 / root

SHA-256: f042691bb268732877a36dd2829cc50786b872960a84579e0eda15aa0e2b3990

OEIS A394083, revision 12, lines 2 and 3, the twenty-three recorded genera, with the offset on line 13

%S A394083 0,0,0,0,1,1,1,3,3,4,6,7,9,11,13,15,17,20,22,25,28,31,35
%N A394083 Genus of the n-cycle complement graph.
%C A394083 Euler lower bound gives a(n) >= Ceiling[(n^2 - 9 n + 12)/12].
%C A394083 a(n) equals this bound for n = 0 or 9 (mod 12).
%C A394083 It is conjectured that a(n) = ceiling((n^2 - 9*n + 12)/12) for all n >= 8 except a(10) = 3. - _Eric W. Weisstein_, Jul 25 2026
%C A394083 The values a(21)-a(25) were obtained by exact genus computation or from the equality cases above, with embedding certificates attaining the Euler lower bound for the computed cases. - _Eric W. Weisstein_, Jul 25 2026
%C A394083 Since the complement of the (n+1)-wheel graph is the disjoint union of an isolated vertex and the n-cycle complement graph, its genus is a(n). - _Eric W. Weisstein_, Jul 25 2026
%H A394083 Eric Weisstein's World of Mathematics, <a href="https://mathworld.wolfram.com/CycleComplementGraph.html">Cycle Complement Graph</a>.
%H A394083 Eric Weisstein's World of Mathematics, <a href="https://mathworld.wolfram.com/OrientableGenus.html">Orientable Genus</a>.
%H A394083 Eric Weisstein's World of Mathematics, <a href="https://mathworld.wolfram.com/WheelComplementGraph.html">Wheel Complement Graph</a>.
%K A394083 nonn,more
%O A394083 3,8
