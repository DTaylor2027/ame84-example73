# A four-site purity obstruction for Clifford encodings of Example 73

Dylan Taylor · [ORCID 0009-0002-2407-2482](https://orcid.org/0009-0002-2407-2482) · 31 December 2026 · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Abstract

We consider a fixed five-qubit phase state, called Example 73, with eleven pure stabilizer ancillas. For every Clifford transformation of the sixteen qubits and every grouping into eight pairs, we prove that at least one four-site marginal has purity at least $9/2048$. The maximally mixed value is $1/256$, so the relative increase is at least $12.5$ percent. The proof combines a published additive stabilizer exclusion with exact finite searches. Call a site full if it supports no nonzero Pauli word commuting with all eleven checks. Maximal mixing on every four sites would force at most four and at least five full sites. The upper bound uses an affine lift test, a Gram matrix constraint and incompatible bounds of $98$ and $102$ on a capped sum over cuts. A divisibility argument for sums of squared Pauli expectations gives the purity gap. The result excludes this Clifford family from $\mathrm{AME}(8,4)$ and leaves the unrestricted problem open.

## Introduction

Consider a pure state of eight four-level systems, or ququarts. Each four-site marginal acts on a space of dimension $256$, so its purity is at least $1/256$, with equality exactly at the maximally mixed state. Absolute maximal entanglement requires equality on all $35$ balanced cuts. The two sides of each cut have the same nonzero spectrum. It therefore suffices to find a single balanced cut on which the purity is strictly larger.

The additive stabilizer exclusion of Ball, Moreno and Simoens [1] rules out a stabilizer solution on eight pairs of qubits. Quantum weight distributions provide a more general link between multipartite entanglement and error correction [2]. A recent circuit search by Gupta et al. [3] found a state with $68$ of the $70$ four-site marginals maximally mixed. This raises a different question. If a fixed nonstabilizer state supplies five input qubits, can a Clifford encoder make every balanced cut maximally entangled?

Here Example 73 is a label for the state specified by the mask in (1). The mask defines the state without recourse to an external list. For this input the answer is negative, with a quantitative gap. Theorem 7.2 bounds the largest four-site purity from below for each encoding. Equivalently, some balanced cut has a deficit of at least $\log_2(9/8)$ bits from the maximum Rényi-2 entropy of eight bits. We make no claim of sharpness and impose no bound on encodings of other logical inputs.

#### Proof outline

Sections 2 and 3 rule out small centralizer shortenings on triples and pairs. Section 4 excludes a common nonzero syndrome by comparing two bounds on the same sum. Together these results force the upper bound in Section 5. Section 6 obtains the contradictory lower bound from singleton lifts. Section 7 converts that contradiction into a purity estimate, including encodings with a short stabilizer check. Appendix A independently checks the additive exclusion used in Section 1.

## 1. Model and logical catalogue

Write $[x,y]$ for the standard symplectic product of binary Pauli labels, ignoring scalar phases. In binary $(x,z)$ coordinates it is $x\cdot z'+z\cdot x'$. Use $J$ for its matrix, with identity off-diagonal blocks and zero diagonal blocks. Each physical site is the symplectic four-space of two qubits. The weight of a word counts nonzero sites. The input logical state $f_{73}$ has amplitudes

$$
f_{73}(t)=32^{-1/2}\exp\left(-\frac{\pi i}{4}
\sum_{a:\operatorname{bit}_a(1478942)=1}(a\cdot t\bmod 2)\right),
\qquad t\in\mathbb{F}_2^5.
\tag{1}
$$

Bits are numbered from zero. A label $q=x+32z$ has translation $x$ and phase index $z$. Use the Hermitian Pauli convention for expectations. Let $Z$ denote the nonzero logical labels with vanishing expectation. The eight pairs can be fixed in advance since permuting qubits is a Clifford operation.

To see why the input lies outside the stabilizer case, write its phase as $\omega^{p(t)}$ with $\omega=e^{\pi i/4}$. For the bit flip at bit zero, the residues $p(t)-p(t\oplus1)$ modulo eight are $0,2,4,6$ with multiplicities $12,8,4,8$, respectively. The two imaginary contributions cancel, so the Pauli expectation is $(12-4)/32=1/4$. In a pure stabilizer state each Hermitian Pauli either acts by a sign or anticommutes with a stabilizer, giving an expectation in $\{1,-1,0\}$. We apply the published stabilizer exclusion to Lagrangian extensions of the check space.

A sixteen-qubit Clifford transformation of the input and eleven zero ancillas carries the ancilla $Z$ operators to an isotropic eleven-dimensional check space $D$ in $\mathbb{F}_2^{32}$. Write $K=D^\perp$, $V=K/D$ and $\pi:K\to V$ for the quotient with the logical coordinates induced by the transformation. It is a symplectic ten-space. A Pauli outside $K$ has zero expectation by anticommutation with a check. Inside $K$, the absolute expectation agrees with the input expectation at its logical label, since the ancilla factor acts on its state by a scalar of unit modulus.

An absolutely maximally entangled state on eight sites has the maximally mixed state on every four sites. In particular every nonidentity Pauli there has zero expectation. Thus a necessary condition is

$$
\operatorname{wt}(d)\ge5\qquad(0\ne d\in D).
\tag{2}
$$

For a set $I$ write $K_I,D_I$ for the subspaces of words supported in $I$, and $A(I)=\pi(K_I)$. The other necessary condition, called H2, is $A(I)\setminus\{0\}\subset Z$ whenever $|I|\le4$. We assume both conditions until the final purity argument. A singleton means a nonzero word supported at one site. A site $i$ is full when $K_{\{i\}}=0$. Write $f$ for the number of full sites.

### Lemma 1.1

For every $I$, $\dim K_I=4|I|-11+\dim D_{I^c}$ and $A(I^c)=A(I)^\perp$.

**Proof**

The syndrome map on $I$ is the transpose, up to symplectic identification, of the restriction of $D$ to $I$. Its rank is $11-\dim D_{I^c}$. The logical images on disjoint supports commute. Their dimensions add to ten by subtracting $\dim D_I$ and $\dim D_{I^c}$ from the respective shortening dimensions.

∎

For $|I|\le4$ the shortening embeds in $V$. In particular a half, meaning the image on four sites, has dimension five. Let $H$ be the catalogue of all five-spaces contained in $Z\cup\{0\}$.

#### Incidence input

Ball, Moreno and Simoens [1] exclude the additive $[[8,0,5]]_4$ stabilizer code by a computer-assisted proof. Corollary 24 supplies the trace-symplectic identification with binary labels. The exclusion follows at the end of Section 5.2 via Lemma 49 and the exclusion of the $[[7,1,4]]_4$ code. Each ququart label maps linearly and bijectively to a two-qubit site, preserving grouped weight. Thus a physical binary Lagrangian contains a nonzero word of weight at most four. Indeed a minimum above five is also impossible, since deleting five sites would otherwise inject a $16$-space into a $12$-space. This is the external input H1. For any logical Lagrangian $\Lambda$, the preimage in $K$ is isotropic by the quotient form and has dimension $11+5=16$. The short word there is outside $D$ by (2). Its nonzero label belongs to $\Lambda$ and to some physical half, padding its support if necessary. Since $\Lambda=\Lambda^\perp$, $\dim(\Lambda\cap h)=\dim(\Lambda\cap h^\perp)$ for any half $h$. This follows by taking the perpendicular of $\Lambda+h$.

#### Finite inputs

The exact test uses the four integer coefficients of powers of a primitive eighth root after reduction by $\omega^4=-1$. The coefficients all vanish precisely at zero expectation. For each translation the sums over phase indices are Walsh transforms. In a basis of a logical subspace use the least set bit as a pivot. Visit the pivots from highest to lowest, with all other pivot columns cleared in each row. Extend the partial basis by one row, retaining an extension only if its entire new coset has zero expectation. Every admissible five-space is reached because every partial space of its echelon basis passes this test. In particular, after choosing a new pivot, each future row has a smaller pivot, is zero at the new pivot and must still be admissible when added to the chosen row. These are the candidate updates in `catalogue.py`. The catalogue yields $475$ labels and $352$ halves, closed under perpendiculars. Write $R=\langle96,512\rangle$ and $W=R\setminus\{0\}=\{96,512,608\}$. Every $h\in H$ has $h\cap h^\perp\cap W\ne\varnothing$. The programs verify these properties directly.

The first six witness bases, in order, are

$$
\begin{array}{ll}
(1,2,4,8,16)&(1,2,8,20,644)\\
(1,2,4,16,264)&(16,129,130,228,264)\\
(1,2,16,388,392)&(1,2,272,388,904).
\end{array}
$$

Read rows from left to right and denote the spans by $\Lambda_r$. Let $S_1$ be the intersection, for $r=1,2,3$, of the unions of nonzero elements of halves meeting $\Lambda_r$ off zero. A singleton label belongs to $S_1$ since for each witness we can orient its incident cut toward the singleton. We have $|S_1|=66$ and $W\cap S_1=\{608\}$. The line, pair and rank-one arguments below use only these first three incidences. The final lower bound also needs any two of the last three. No minimality is claimed. Notation for subspaces is local to each section. In particular $R$ and $G$ will be redefined in the rank-one argument.

Throughout the next three sections assume distance, H2 and incidence for $\Lambda_1,\Lambda_2,\Lambda_3$ only. All finite counts refer to the companion source archive. Algorithms use exact binary and integer operations with equality checks, including in hashed searches.

## 2. Line triples and affine spaces of lifts

### Theorem 2.1 · A

Every three-site shortening has dimension at least two.

**Proof**

By Lemma 1.1 every triple has dimension at least one. Suppose $C$ is a triple with $K_C=\langle c\rangle$ and write $v=\pi(c)\ne0$, $U=C^c$. Then $D_U=0$, so projection identifies $K_U$ with $V_0=v^\perp$ isometrically. Write $\phi_i$ for the letter on $i\in U$ of this unique lift. Put

$$
h_i=A(C\cup\{i\}),\qquad p_i=h_i^\perp=A(U\setminus\{i\}).
$$

Thus $v\in h_i$, $\ker\phi_i=p_i$ and $\phi_i$ has rank four. We have $\bigcap_i p_i=0$. An element in the intersection over any four indices has support in one site, so belongs to $S_1\cup\{0\}$. These conclusions use the uniqueness of the lift on $U$.

#### Enumerating the five forms

The five pulled-back alternating forms $\omega_i=\phi_i^*J$ add to the form on $V_0$. Via the symplectic pairing, $V_0^*=V/\langle v\rangle$, so $\omega_i$ is a full-rank bivector on $h_i/\langle v\rangle$. In four coordinates an alternating matrix has rank four precisely when

$$
m_{01}m_{23}+m_{02}m_{13}+m_{03}m_{12}=1.
$$

There are $28$ choices. Conversely each is realizable locally since all symplectic forms of dimension four are equivalent. The target bivector is $\sum_{j=0}^4\bar e_j\wedge\bar e_{j+5}$ in the quotient, where $e_j$ denotes the logical coordinate with bit $j$ set.

Exactly $85$ nonzero labels pass the preliminary test that the intersection of $h^\perp$ over all $h\in H$ containing $v$ is zero. An empty family has intersection $V$. Each $p_i$ contains a nonzero point of $R$. If $v$ did not commute with $R$, the line $R\cap V_0$ would lie in all $p_i$, which is impossible. Consequently all three labels of $W$ lift on $U$. Their weights are the numbers of indices for which they are outside $p_i$. For $96,512$ these weights are at least two by the singleton test. For $608$ the weight is at least one. If $v\in W$ its exterior weight is at least two since its two disjoint representatives add to a check. In particular the case of weights three on $C$ and two on $U$ is included.

The program `lines.cpp` enumerates multisets of five local records (a half and a bivector), grouped by the two indicators for $96\notin p_i$ and $512\notin p_i$. The indicator for $608$ is their XOR because $p_i$ meets $R$ off zero. For each color multiplicity it partitions the records into two and three, stores all two-term sums translated by the target, and matches all three-term sums. It orders repeated colors within and across the groups, allowing equality. When $v\in W$ has exterior weight two, the two active forms must have equal contraction against $v$, since their sum against $v$ is zero. The code uses this to shorten the search, then compares the full sums. After the tests on the fivefold and fourfold intersections, $6\,969\,856$ form solutions remain. Discarding the forms gives $1\,913\,520$ distinct records $(v,\{h_i\}_{i\in U})$, with repetitions of halves allowed.

#### Independent enumeration of the common input

A separate program starts from the phase mask and visits every reduced row echelon matrix for a binary five-space in ten coordinates. The $252$ pivot profiles give $109\,221\,651$ spaces and the same $352$ admissible halves. For each nonzero $v$, it chooses a multiset of five halves containing $v$ before choosing the forms. Write $m_x$ for the number of their perpendiculars containing a nonzero point $x$, counted with repetition. The intersection conditions are exactly $m_x\le 3+\mathbf{1}_{x\in S_1}$. Four occurrences give a singleton, and five contradict injectivity.

For each of the $818\,914\,816$ eligible multisets, choose quotient coordinates $L_i$ on $V_0/p_i$. With $J_0$ the restricted Gram matrix, solve
$$
\sum_{i=1}^5 L_i^{\mathsf T} M_i L_i=J_0
$$
in alternating four-by-four matrices. The upper triangles give $36$ binary equations in $30$ unknowns. Surjectivity of $L_i$ makes the pullback injective on forms. In each of the $92\,946\,624$ consistent systems, translate a particular solution by the entire nullspace, require all $M_i$ to have rank four and impose nondecreasing form order within repeated halves. This includes equal choices. No weight-specific pruning is needed. In particular $v$ spans the radical of $J_0$, so it cannot be active at just one site because the resulting contraction would be nonzero.

After identifying halves by their label sets and forms by their $36$ Gram entries, the two sorted lists agree entry by entry on all $6\,969\,856$ tuples. Their projections agree on all $1\,913\,520$ records and their multiplicities. This tests the shared input to the two line arguments before either downstream search. As a further check, count a site $i$ as active when $v\notin h_i^\perp$. The numbers of form tuples with two, three and four active sites are $6\,493\,696$, $443\,904$ and $32\,256$, respectively. In particular the search includes the three-site case.

#### A necessary affine space of lifts

Choose $a\in C$ with $c_a\ne0$ and set $Q=C\setminus\{a\}$, $X=U\cup\{a\}$. Since $K_C$ is generated by $c$, $K_Q=0$. By Lemma 1.1, $A(X)=V$ and $\dim D_X=3$. Restriction to $U$ is injective on $D_X$ by distance. Its image $Y\subseteq\bigoplus_{i\in U}\mathbb{F}_2^4$ has dimension three, and its nonzero words have at least four nonzero sites. Fix any logical $w$ with $[w,v]=1$ and choose a lift in $K_X$. If its restriction to $U$ is $b$, the restrictions of all its lifts in $K_X$ form the affine three-space $b+Y$.

The following test uses the actual alternating form at each site. Identify the physical letters at $i$ by the four functionals in a basis of $h_i/\langle v\rangle$. On $V_0$ their common kernel is $p_i$, so this is a change of coordinates on a four-space, with an invertible alternating matrix $M_i$ for its form. Write $l_i(x)$ for the four values on $x$, and $l(x)=(l_i(x))_{i\in U}$. Define

$$
F(z)(x)=\sum_{i\in U} z_i^{\mathsf T}M_i l_i(x),\qquad x\in V_0.
$$

The map $F$ to $V_0^*$ has rank nine because $l$ is injective and the direct sum of the $M_i$ is nonsingular. Thus each prescribed pairing functional has exactly $2^{11}$ preimages.

For $\epsilon\in\{0,1\}$ define $L_\epsilon$ to be all $z$ satisfying

$$
\begin{aligned}
F(z)(x)&=[\epsilon w,x]\quad(x\in V_0),\\
|\{i\in U:z_i=l_i(x)\}|&\le1
\quad(x\in V_0,\ x+\epsilon w\notin Z\cup\{0\}).
\end{aligned}
$$

Then necessarily

$$
Y\setminus\{0\}\subseteq L_0\cap\{z:\operatorname{wt}(z)\ge4\},
\qquad b+Y\subseteq L_1 .
\tag{3}
$$

For the first equality in the definition, pair a lift of $\epsilon w$ on $X$ with the unique lift of $x$ on $U$. For the second condition, two matching exterior letters would cancel when these words are added. The sum would have support on at most three sites in $U$ and at most one other site, namely $a$. Its logical label is $x+\epsilon w$, which by H2 must be zero or in $Z$. This also explains why the weight-four lower bound is imposed only on nonzero check restrictions. No assumption about the other two letters of $c$ is used.

#### Finite verification of the affine condition

The second search starts at all $1\,913\,520$ multisets above. It uses no further propagation or logical symmetries. To reconstruct the local forms independently, take a basis of $V_0$ and evaluate each of the $28$ possible matrices on the nine basis images at its site. The resulting $36$ entries above the diagonal determine each pulled-back form. Enumerate the five choices with sum equal to the Gram matrix of that basis, ordering the forms at repeated halves. For every record the multiplicity agrees with the first enumeration. Consequently one must test $6\,969\,856$ form choices.

Choose the least positive integer label $w$ pairing to one with $v$. For each $\epsilon$ and each pair $i,j$, mark the pairs of letters $(l_i(x),l_j(x))$ forbidden by the second condition on $L_\epsilon$. Binary elimination gives a basis of $\ker F$ and a particular solution to the $\epsilon=1$ equations. Use that same basis for both solution sets, translating the second by this solution. Thus XOR of indices represents addition of a kernel vector in either set. Retain each index satisfying the pair tests and, at $\epsilon=0$, the weight test.

For the surviving nonzero kernel indices, take $i<j<k$ with $(i\oplus j)>j$ and all three sums of $k$ with a nonzero member of $\langle i,j\rangle$ greater than $k$ in integer order. Require all seven nonzero sums to be retained. This reaches every possible three-space because one may choose its least nonzero member, its least member outside the first span, then its least member outside the second span. For each such space try every retained affine index as a translate and require all eight indices in that translate to survive the $\epsilon=1$ tests.

| First failing condition | Form choices |
| --- | --- |
| Fewer than eight eligible affine indices | $6\,653\,440$ |
| Fewer than seven eligible nonzero kernel indices | $4\,096$ |
| No kernel three-space | $303\,104$ |
| No compatible affine translate | $9\,216$ |
| Surviving form choices | $0$ |

The program `cosets.cpp` performs this exhaustion. The counts exhaust the input and contradict (3).

∎

## 3. Nonempty pairs in all weight regimes

### Theorem 3.1 · B

Every pair $Q$ satisfies $K_Q\ne0$.

**Proof**

Suppose instead that $Q$ is empty. Put $X=Q^c$, $Y=D_X$. By shortening $\dim Y=3$. At $i\in X$ write $E_i=Y|_i$ and $B_i=A(Q\cup\{i\})$. The kernel of restriction on $Y$ has dimension $\dim B_i-1\ge1$ by Theorem 2.1. These six kernels are disjoint off zero by distance. A single kernel of dimension two would require at least $3+5>7$ points. Thus they are six distinct lines $\langle y_i\rangle$ in $\mathbb{F}_2^3$. Both $E_i$ and $B_i$ are planes. Here and below a plane has binary dimension two. The projection $K_{Q\cup\{i\}}\to E_i^\perp$ is an isomorphism by emptiness and dimension. The $B_i$ are pairwise disjoint off zero because a common nonzero label would have equal lifts by distance, giving a word on $Q$. Write $h_{ij}=A(Q\cup\{i,j\})$. Then $B_i+B_j\subset h_{ij}$.

#### Local forms

Number $X$ from zero so that $y_i=i+1$ in binary. Let $S$ be the sites with nondegenerate restriction on $E_i$ and put $k=|S|$. On such sites the form pulled back to $Y$ is $\det(y_i,-,-)$, the unique nonzero alternating form with that kernel. Elsewhere it vanishes. Thus $\sum_{i\in S}y_i=0$. The three possibilities up to permutations induced by linear maps fixing $7$ are

$$
S=\varnothing,\quad \{0,1,2\},\quad \{0,1,4,5\}.
$$

Indeed a zero-sum triple is a line avoiding $7$, and a zero-sum four-set omits two points summing to $7$. The stabilizer of $7$ acts transitively on the complements to its span (the triples) and on the three nonzero cosets of that span (the omitted pairs).

#### Offsets

Put $G=\sum B_i$. Here $G$ is local to the pair proof. Every label lifts on $X$ by duality. The lifts of $x\in G^\perp$ have letters in $E_i$ because they commute with $K_{Q\cup\{i\}}$. Equivalently their coordinates in $Y/\langle y_i\rangle$ are given by affine lines $L_i=\{u_i,u_i+y_i\}$ in $Y$, up to simultaneous translation by $Y$. The map from $G^\perp$ to the quotient of tuples is linear and injective. All representatives on $X$ are obtained by translations. In particular, setting

$$
s(x)_{ij}={\bf1}[L_i\cap L_j=\varnothing]
={\bf1}[x\notin h_{ij}^\perp]
$$

gives a linear signature, since the intersection test is the vanishing of $\det(y_i,y_j,u_i+u_j)$. The minimum weight on $X$ is six minus the largest number of lines through any point. As there are twelve incidences on eight points this weight is at most four. Hence every nonzero label of $G^\perp$ belongs to $Z$.

A tuple must satisfy $\sum_{i\in S}\det(y_i,d,u_i)=0$ for every $d\in Y$. The symplectic product of two labels equals $\sum_{i\in S}\det(y_i,u_i,u'_i)$. For $k=3$ the projection of $Y$ to the three symplectic planes is Lagrangian, so translating clears those three coordinates. For $k=4$ the projection is an isotropic three-space in dimension eight. Its perpendicular modulo itself is a symplectic plane. The nonzero signatures for $k=0,3,4$ number $511,63,63$, respectively. For injectivity, a zero signature means that six lines of distinct directions meet pairwise. If three are not concurrent, they lie in a common affine plane. A fourth line meeting all three must then lie in that plane because a line outside has at most one point in it. A binary affine plane has only three directions. Thus every triple is concurrent, and the first two lines determine the common point. This point clears all offsets. Linearity now implies injectivity. The quotient has $4^6/8=512$ elements before the orthogonality restriction. For $k=3,4$ the projection of $Y$ onto $S$ is injective, so orthogonality imposes three independent equations, leaving $64$ elements including zero.

Whenever a representative vanishes on $S$, each remaining $E_i=E_i^\perp$ gives a linear isomorphism $M_i:Y/\langle y_i\rangle\to B_i$ using the preceding local lift. Subtract these lifts. The remaining centralizer word is on $Q$ and must vanish. Consequently

$$
\sum_{i\notin S}M_i(u_i(x))=x.
\tag{4}
$$

For $k=0$ this also gives $\sum_i M_i(d\bmod y_i)=0$ for $d\in Y$. For $k=4$, if $R\subset G^\perp$, at least one nonzero element of $R$ can be cleared on $S$, since its projection to the symplectic plane above is isotropic.

#### The Gram test

Choose a basis for each $B_i$ and lift both elements on $Q\cup\{i\}$. Write $\Sigma$ for the logical sum on the abstract direct sum of these six planes and $P_Q$ for the projection of the sum of lifts onto $Q$. The $12$ by $12$ matrix $M$ of the pairing on $Q$ has off-diagonal blocks given by the logical products. On diagonal blocks add the alternating two-dimensional matrix exactly on $S$, since $E_i^\perp$ is symplectic precisely there. Thus $\operatorname{rank}M\le8$. For $k=3,4$ a word in $\ker P_Q\cap\ker\Sigma$ would be a check on $X$ with letters in $E_i\cap E_i^\perp$, vanishing on $S$. It is zero by distance, and the local isomorphisms then give the zero tuple. Hence $\dim\Sigma(\ker M)\ge\dim\ker P_Q\ge4$.

### Lemma 3.2 · Zero rows at full Gram rank

Suppose $M$ has rank eight. If the two rows indexed by $B_i$ vanish, every nonzero element of $B_i$ has a singleton lift at $i$. In particular,
$$
 B_i\setminus\{0\}\subseteq S_1,\qquad
 B_i\subseteq h_{j\ell}^{\perp}\quad(i\notin\{j,\ell\}).
$$

**Proof**

Let $J_Q$ be the nonsingular symplectic matrix on the eight binary coordinates of $Q$. Since $M=P_Q^{\mathsf T}J_Q P_Q$, rank eight forces $P_Q$ to be onto. Thus $P_Q^{\mathsf T}J_Q$ is injective and $\ker M=\ker P_Q$. Symmetry turns the two zero rows into zero columns. Both corresponding basis vectors and every combination therefore have zero projection on $Q$. Their chosen lifts were supported on $Q\cup\{i\}$, so every nonzero combination is supported exactly at $i$. The singleton incidence condition gives the first inclusion. Such lifts are disjoint from $Q\cup\{j,\ell\}$, so their labels are in the opposite half, giving the second inclusion.

∎

Below rank eight the restriction of the form to the image of $P_Q$ can have a nonzero radical. The zero-row implication is used only at rank eight.

#### A singleton special case

Call $i$ exceptional if $B_i$ does not commute with $R$. If a label of $W$ has a singleton lift it is $w=608$ at some $s\in X$ by emptiness of $Q$. We first show that no $j\ne s$ is exceptional. At each $i\ne s$, $B_i$ commutes with $w$. At most two edges $\{s,i\}$ have $w\in h_{si}^\perp$ because clearing $s,i$ in the singleton lift requires the check $y_i$ with letter at $s$ equal to the singleton letter, and a nonempty fiber of $Y\to E_s$ has size two.

If $j\ne s$ is exceptional, all $h_{jl}^\perp$ meet $R$ precisely in $\langle w\rangle$. Select $i\ne j,s$ with $w\notin h_{si}^\perp$. Set $A=h_{sj}$, $B=h_{ij}$, $H'=h_{si}$. Then $A,B$ belong to the class of $16$ halves whose opposite meets $W$ only in $w$, and $A\cap B$ contains a point pairing nontrivially with $96$. The half $H'$ is one of the $64$ containing $w$ but missing it on the opposite side. The catalogue gives

$$
\dim\big((A\cap H')+(B\cap H')\big)\le3.
$$

The counts at dimensions $1,2,3$ are $768,3200,7296$. But this sum contains the two disjoint planes $B_s,B_i$, a contradiction.

#### Reduction of the exceptional cases

At any exceptional $i$, $R\cap B_i^\perp$ is a line since $h_{ij}^\perp$ meets $W$. Its point $w'$ occurs in all five $h_{ij}^\perp$. There are two lifts on $X\setminus\{i\}$, differing by $y_i$, which is nonzero at every other site. At every such site one lift vanishes. The supports therefore partition the five sites. Neither support is empty. The smaller weight is exactly two. Indeed weight one is possible only for $608$ at $s$, and the preceding paragraph would then require $i=s$, outside the two lifts. Two exceptional sites would give the same point by their common edge and the same weight-two lift by distance. Its support avoids both exceptional sites. The two complementary weight-three lifts would differ by a nonzero check supported on at most four sites. Hence at most one site is exceptional. For $k=0$, any lift of $R$ commutes locally with $Y$ at all nonexceptional sites since its letters there lie in the isotropic $E_j$. Global commutation forces this at the last site too, excluding an exception.

Let $i$ be the single exception. For a proposed shorter support $P$ the offset of $w'$ is $u_j=y_i$ on $P$ and zero elsewhere, since the two lifts differ by $y_i$ and are disjoint. This applies also at $i$, where both lifts vanish. Impose commutation with $Y$ and reduce by the permutations preserving $7,S$. At $k=3$ there are $15$ possible marked pairs $(i,P)$ in four orbits, and at $k=4$ there are eight in two orbits. For each and each $w'\in W$ enumerate disjoint planes in halves, using all $14\,949$ planes at the exception and the $4\,053$ commuting planes elsewhere. Require $h_{ij}$ to contain both endpoint planes and to realize the prescribed signature bit of $w'$ on every edge. When the shorter or longer support lies wholly outside $S$, require $w'$ to be a sum of nonzero endpoint labels on that support by (4). The program `exceptional.py` finds $32\,768$ leaves for each $k$. At $k=3$ all fail the Gram kernel image bound. At $k=4$ each fails the necessary signature test on some element of $G^\perp$, allowing any compatible half independently on each edge.

#### No exception

Now $R\subseteq G^\perp$. Enumerate the ordered pair of signatures for $96,512$. Their XOR is the signature of $608$. Require the two lifts to commute. The three rows below classify the smallest weight among representatives of $W$ on $X$, independent of what happens outside $X$. For weight one require $608\in B_s$, where the offset calculation locates its singleton. Since its nonzero letter belongs to $E_s\cap E_s^\perp$, necessarily $s\notin S$. In the weight-two case neither $96$ nor $512$ nor $608$ is a singleton on $X$. For each cell the first count is the number of ordered signature pairs up to the indicated site action. The second counts assignments of six planes summed over those representatives, without orbit weights. It includes disjointness and edge-half compatibility. The weight-one row already requires $608\in B_s$. At $k=4$ the count also enforces the nonzero-summand test below for each clearable label other than a singleton $608$. The counts precede the remaining local-map, Gram and signature-extension tests.

| Weight on $X$ | $k=0$ | $k=3$ | $k=4$ |
| --- | --- | --- | --- |
| One | $391\ /\ 2\,834\,432$ | $75\ /\ 274\,432$ | $53\ /\ 26\,624$ |
| Two | $6285\ /\ 63\,491\,072$ | $391\ /\ 4\,309\,504$ | $201\ /\ 342\,528$ |
| At least three | $3732\ /\ 1\,238\,016$ | $28\ /\ 0$ | $0\ /\ 0$ |

To construct the lists one can loop over all $4^6$ choices of offsets modulo the six lines, retain the prescribed orthogonality and keep one tuple for each signature. For $k=3$ use the representative cleared on $S$. For $k=0$ arbitrary representatives suffice because the diagonal equations remove common translations. For $k=4$ clearability and the pairing are independent of the chosen lift. An additional program `orbit_cover.py` fixes the first letter to zero, uses the remaining translation to clear the low bit at the second site, and checks coverage by the submitted representatives using all invertible linear maps fixing $7$ and preserving $S$. Across the nine cells it checks $247\,074$ ordered signature pairs against $11\,156$ representatives. The code `orbits.py` enumerates offsets and quotients by site permutations preserving the kernel labels up to a common linear map fixing $7$ and preserving $S$. The code `commuting.cpp` enumerates pairwise disjoint commuting planes, requiring a half containing both at each edge with the specified two bits. For $k=4$ a point clearable on $S$ must lie in the sum of the other two planes. If its minimum weight is two, both summands must be nonzero. For the singleton $608$ the test explicitly permits a zero summand.

At $k=0,3$, impose (4) on $R$ with invertible blocks, then require $G^\perp$ to lie in the sum of the isotropic-site planes. At $k=4$ impose the Gram rank and zero-row tests above. For every $x\in G^\perp\setminus\{0\}$ require a possible nonzero signature consistent with some allowed half at each edge. Finally, extend the two fixed signatures to a basis of $G^\perp$, requiring a single half per edge consistent with all basis bits. For $k=0$ require signature independence and solve (4) plus the diagonal equations as a binary system, even allowing singular blocks at this last stage. For $k=3$ test all $6^3$ invertible blocks. For $k=4$ also require the pairings on $S$ to agree with the basis pairings. All nine cells have zero survivors. Together with the exceptional cases this proves the assertion.

∎

#### Diagnostic for Lemma 3.2

The weight-two cell at $k=4$ illustrates the role of the lemma. The edge test at rank eight rejects $335\,232$ of $342\,528$ assignments at that stage. In a separate run, gram.py records the decision but defers just this rejection. The other tests then leave $58\,368$ assignments. In each one, $M$ has rank eight and the two rows of each of $B_2$ and $B_3$ vanish. Each assignment fails the opposite-half test on at least one edge with its prescribed bits. Independently of that edge test, at least one of the two planes has a nonzero label outside $S_1$. Thus either consequence of the lemma excludes all $58\,368$ remaining assignments.

## 4. Excluding a common syndrome

### Theorem 4.1 · Rank-one syndrome exclusion by four-site shortenings

Assume the binary eleven-check model, minimum check site weight at least five, H2, and incidence for $\Lambda_1,\Lambda_2,\Lambda_3$. The syndromes of any choice of one nonzero Pauli letter per site span at least two dimensions. The argument uses no assumption on the minimum weight of a lift of a label in $W$ and is independent of Theorems A and B.

**Proof**

For the chosen letters $e_i$ write $E=\bigoplus_i\langle e_i\rangle$, identified with the binary eight-space by coefficients. Write $\pi:K\to V$ for the logical quotient. Suppose the syndrome rank is at most one. Then $\dim(E\cap K)\ge7$. The image $G=\pi(E\cap K)$ is isotropic in the ten-dimensional $V$, so $B=D\cap E$ has dimension at least two. A binary three-space in $B$ would have total weight at least $7\cdot5$ and at most $8\cdot4$. Consequently $\dim B=2$, the rank is exactly one, and $\dim G=5$. In particular $G$ is Lagrangian.

#### Masks and the logical catalogue

The three nonzero masks in $B$ have total weight even, at least 15 and at most 16. Their weights are $5,5,6$, with no zero column. The two weight-five words intersect in two positions. Relabel to obtain $B=\{0,31,227,252\}$ with bit positions numbered from zero. Denote the three column groups by $X,Y,Z_0$ of sizes $3,3,2$, so a word of $B$ is constant on each group with values $(u,v,u+v)$. Every coset of $B$ in $E$ has mean weight four. Every nonzero label in $G$ therefore has a representative of weight at most four and, by H2, lies in the zero-expectation set. Thus $G$ belongs to the catalogue $H$ of admissible logical halves.

Let $\sigma\ne0$ be the common nonzero syndrome and $F$ the mask of positions with this syndrome. Put $R=F^{\perp_{\rm dot}}=E\cap K$. Then $B\subset R$ and $\pi$ induces an isomorphism $\phi:R/B\to G$. The numbers of selected positions in $X,Y,Z_0$ have the same parity. The two size-three groups can be interchanged and each group can be permuted internally. These counts give the eight nonempty orbits in the table below. In particular neither a singleton nor the full mask is possible.

#### A second Lagrangian

Set $D_0=D\cap E^\perp=\ker(\sigma:D\to\mathbb{F}_2)$ of dimension ten. The quotient $E^\perp/E$ is the direct sum of the eight symplectic planes $e_i^\perp/\langle e_i\rangle$. The image $C=(D_0+E)/E$ has dimension $10-2=8$ and is Lagrangian there. Use $A_j$ for its weight distribution, with weight counted on these eight planes. A word of weight $r>0$ has four lifts in $D_0$ differing by $B$, of mean weight $r+(8-r)/2$. Thus $A_1=0$, and for $r=2$ all four lifts have weight exactly five.

#### The weight-two supports form a matching of size at most two

Outside such a support all lift letters are bits times $e_i$. The four bit counts after the toggles $(u,v,u+v)$ must be constant. In each group the number of zeros outside the pair therefore equals the number of ones, because the three signed imbalances are the coefficients of the three independent nonconstant characters of $\mathbb{F}_2^2$. The two omitted sites must be one in $X$ and one in $Y$. Two distinct words on the same pair would sum to a word of weight one or two. Weight one is impossible. In the weight-two case their two balanced strings on $Z_0$ add to a constant string, impossible. If two pairs share just one endpoint, isotropy forces equal letters there in the quotient plane. Their sum then has a pair in just one group, also impossible.

For three disjoint pairs, choose lifts $d_1,d_2,d_3$. For the sum of two lifts, the outside positions consist of the unused pair and $Z_0$. On the unused pair write the bits as $x,y$ and on $Z_0$ as $z,z$, since two balanced strings add to a constant. Then $x+y+z=1$ in $\mathbb{F}_2$, since otherwise adding a word of $B$ clears all four positions. Add the three such equations. Each lift contributes both complementary bits in each of $X$ and $Y$, and the same $Z_0$ coordinate twice. The left side is zero and the right side is one. Hence $A_2\le2$.

#### A cut score and its physical upper bound

For the shortening $C_J$ on $J$, put $r_J=\dim C_J$ and

$$
T_C=\sum_{|J|=4}(2^{r_J}-1),\qquad
T_C^{(2)}=\sum_{|J|=4}\bigl(2^{\min(r_J,2)}-1\bigr).
$$

Both sums use all 70 four-sets. Complementary dimensions are equal because the orthogonal of the projection of $C$ onto $J$ is $C_J$, and that projection has dimension $8-r_{J^c}$. Write $a=A_2,b=A_3,c=A_4$. Counting containing four-sets gives $T_C=15a+5b+c$. Let $K_j(i)=[t^j](1+3t)^{8-i}(1-t)^i$. Character orthogonality for $C=C^\perp$ gives $256 A_j=\sum_i K_j(i)A_i$. Indeed the local character sum on the three nonzero letters equals $3$ at a zero coordinate and $-1$ otherwise. For $j=0,1,2,3$ these equations yield

$$
\begin{aligned}
A_5&=168+4a-6b-4c, & A_6&=-84-11a+8b+6c,\\
A_7&=168+4a-3b-4c, & A_8&=3+2a+c .
\end{aligned}
$$

The parity calculation below is the shadow enumerator argument [4] specialized to the self-dual binary space used here.

Weight parity is linear on $C$ because on one symplectic plane the polarization of the nonzero indicator is the symplectic product. Thus there is a vector $t$ whose pairing with $C$ equals this parity. The same character sum shows that $S_j=2^{-8}\sum_i(-1)^i K_j(i)A_i$ counts weight-$j$ words in $t+C$. Substitution gives $16S_0=b+c-26-a$ and $4S_2=42+5a-3b-c$. Hence

$$
T_C^{(2)}\le T_C=58+24a-16S_0-8S_2\le 58+24a.
$$

For $a\le1$ this is at most 82.

If $a=2$, by a permutation and local symplectic changes the two words may be fixed to $Z_0Z_1$ and $Z_2Z_3$ (here subscripts on Paulis are site indices). Let $M$ be their span. The correspondence $C\mapsto C/M$ is a bijection with Lagrangians of $M^\perp/M$ on six effective qubits. On either merged pair one can use $XX$ and $ZI$ for the effective $X,Z$, and take all four lifts modulo $M$. No graph-state classification is needed.

For completeness, project a six-qubit Lagrangian to its $X$ coordinates to obtain $U\subseteq\mathbb{F}_2^6$. Its vertical kernel is exactly $U^{\perp_{\rm dot}}$. The possible $Z$ parts modulo that kernel are maps $U\to U^*$, symmetric by isotropy. Conversely every symmetric matrix, with arbitrary diagonal, yields one such Lagrangian. The program `capacity.cpp` loops over the reduced row echelon bases of $U$ and all these symmetric matrices. For each lift with $A_1=0,A_2=2$ it computes $T_C$ by weights. Cases with $T_C<98$ cannot exceed 98 after capping. For every other case it counts words with support contained in each four-set and caps that count at four before subtracting one. Of $4{,}922{,}775$ quotient Lagrangians, $1{,}275{,}264$ meet the two weight conditions. The maximum $T_C^{(2)}$ is $98$, attained $155{,}520$ times. This proves the uniform physical bound $T_C^{(2)}\le98$.

#### The logical lower bound on the same score

Fix a four-set $J$, $h=A(J)$, $A(J^c)=h^\perp$. Both $G\cap h$ and $G\cap h^\perp$ have the same dimension $d$, by taking the perpendicular of $G+h$. For $E_J$ the chosen-letter subspace supported on $J$, $\pi(R\cap E_J)$ has dimension $4-\mathbf 1_{F\cap J\ne\varnothing}$ by distance. Hence $d\ge3$.

Assume $F$ meets $J^c$. For $v\in G\cap h$, take lifts $x\in R$ and $y\in K_J$. Then $x+y\in D$ pairs to zero with the chosen letter at a site in $F\cap J^c$, so $\sigma(x+y)=0$. Its class in $C$ is supported on $J$. This linear map to $C_J$ is well-defined because $x$ is unique modulo $B$ and $y$ is unique by distance. The class vanishes precisely when $y\in E_J$. Thus the kernel is $\pi(R\cap E_J)$ and

$$
r_J\ge d-4+\mathbf 1_{F\cap J\ne\varnothing}.
$$

On a split mask this gives $r_J\ge d-3$. Since $d\le5$, capping the dimension at two preserves the lower bound. For $|F|=4$ at most one unordered cut has an unsplit mask. Apply the preceding argument on the side disjoint from $F$ to get $r_J\ge d-4$ on that pair. Its combined contribution drops by at most $2[(2^2-1)-(2^1-1)]=4$. The resulting lower bound on the total score is proved only for $|F|\ge4$. With a smaller mask, several cuts can be unsplit and the same correction need not suffice. For the masks $3,12,37$ the incidence test alone excludes every map. No score comparison is used for them.

#### Exhaustive finite lower-bound check

The program `catalogue.py` derives the zero set from the phase mask, using the four rational coordinates of powers of the eighth root of unity. It builds the admissible halves by extending echelon bases whose nonzero subset sums have zero expectation. There are 475 zero labels, 352 halves and 16 Lagrangian choices for $G$. A singleton must belong to the union of halves hit by each witness separately, hence to their intersection $S_1$ of size 66. Indeed a Lagrangian witness meets opposite halves in equal dimension.

For each $F,G$, `lower.cpp` enumerates linear isomorphisms $\phi:R/B\to G$ by independent images of a fixed basis, requiring the singleton classes outside $F$ to land in $S_1$. For each unordered cut choose one orientation $J$. A candidate $h\in H$ is compatible if the classes of $R\cap E_J$ map into $h$ and those of $R\cap E_{J^c}$ into $h^\perp$. The code expresses the two inclusions by pulling back bases of the annihilators of $G\cap h$ and $G\cap h^\perp$ in $G^*$. Their dimensions are $k=5-d\le2$. It tests each witness for a nonzero hit in the union over compatible halves and cuts. For each cut separately take the largest compatible $k$. This minimizes the paired contribution $2(2^{2-k}-1)$, with possible values $6,2,0$. Independent choices and union of hits relax the physical constraints. Subtract four once when $|F|=4$.

| $F$ | 3 | 12 | 37 | 15 | 108 | 61 | 111 | 253 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Maps | 0 | 0 | 0 | 197376 | 206080 | 818304 | 2198784 | 2801664 |
| Minimum | – | – | – | 118 | 118 | 104 | 106 | 102 |

Every surviving map forces $T_C^{(2)}\ge102$, contradicting $T_C^{(2)}\le98$. This eliminates syndrome rank one, and rank zero was excluded at the start.

∎

### Corollary 4.2 · Common syndrome on full sites

Assume the hypotheses of Theorem 4.1 and that there is at least one full site. No nonzero syndrome belongs to the images of the local syndrome maps at all full sites.

**Proof**

Otherwise take a preimage of that syndrome on each full site, and a nonzero kernel letter on every remaining site. These choices have syndrome rank one.

∎

## 5. The full-site obstruction from projected syndromes

Let $s_i:E_i=\mathbb{F}_2^4\to D^*$ be defined by $s_i(u)(d)=\langle u,d_i\rangle_i$. Write $U_i=\operatorname{im}s_i$. Call $i$ full if $\dim U_i=4$, let $T$ be the set of full sites, and put $f=|T|$. A plane below has vector dimension two. Consider the following consequences of Theorems 3.1 and 4.1 for $f\ge5$, respectively.

$$
\begin{aligned}
\mathrm{(P)}\quad & U_i\cap U_j\ne0\quad(i,j\in T,\ i\ne j),\\
\mathrm{(N)}\quad & \bigcap_{i\in T}U_i=0.
\end{aligned}
$$

Indeed a nonzero pair word on full sites uses equal nonzero syndromes. A common nonzero syndrome on $T$, together with a nonzero kernel letter at each other site, gives a rank-one choice.

### Theorem 5.1 · Projected syndrome obstruction

Assume the binary eleven-check model with minimum site weight at least five, (P) and (N). Then $f\le5$. If H2 holds and each of $\Lambda_1,\Lambda_3$ meets some four-site image off zero, then $f\le4$.

**Proof**

Suppose $f\ge5$. On any four sites the syndrome images span $D^*$, since an annihilating check vanishes on those four sites. Thus $K_I$ on a half is the five-dimensional kernel of the sum of the local maps, and it embeds isometrically in $V$. Complementary logical halves have equal symplectic rank, since they are orthogonal complements of dimension five and have the same radical.

#### A repeated nonzero syndrome

Pick $p\ne0$ of largest multiplicity $c$ among the full sites, and let $C=\{i\in T:p\in U_i\}$. By (N), $c<f$. If $c\le2$, select one nonzero $q_{ij}\in U_i\cap U_j$ per full pair and take its pair word. On four full sites the six words are dependent. The edges in any nonzero binary relation have no incident vertex of degree one or two, because letters there are nonzero and pairwise distinct. Hence all six edges occur. In a numbering of five full sites, the equations at site 1 for $1234$ and $1235$ then give $q_{14}=q_{15}$, impossible. Thus $3\le c<f$.

#### Common planes

Fix $a\in T\setminus C$, choose $0\ne x_i\in U_i\cap U_a$ for $i\in C$, and put $W=U_a+\langle p\rangle$. Each $U_i$ for $i\in C$ meets this five-space in at least a plane. If another $b\in T\setminus C$ exists, we claim there is a three-space $W_0\subset W$ meeting *every* full site in at least a plane. Set $M=U_a+U_b$, $d=\dim(U_a\cap U_b)\ge1$, $t_i=\dim(U_i\cap M)$, and choose $0\ne y_i\in U_i\cap U_b$.

If $p\in M$, then $t_i\ge2$. For distinct $i,j\in C$ we have $11\le 8-d+(4-t_i)+(4-t_j)$, forcing $d=1$ and $t_i=t_j=2$. Thus $y_i=x_i$ or $x_i+p$, since $p\notin U_b$. All $x_i$ lie in the plane $L=U_a\cap(U_b+\langle p\rangle)$ of dimension $4+5-7=2$. If $p\notin M$, the images of $U_i,U_j$ modulo $M$ share a nonzero point. Subtracting one from the same upper bound gives $d+t_i+t_j\le4$. If $d=1$, at least $c-1$ of the $t_i$ equal one, forcing their $x_i=y_i$ to be the same point in $U_a\cap U_b$. Together with $a,b$ this exceeds $c$. Hence $d=2$ and all $t_i=1$, so $x_i=y_i$ lies in the plane $L=U_a\cap U_b$.

In both cases the $x_i$ span $L$ since otherwise they are all equal, contradicting maximality at $a$. Thus $L$ is independent of $b$ and $W_0=L+\langle p\rangle$ lies in $U_b+\langle p\rangle$ for each such $b$. It meets $U_b$ in a plane, contains $L\subset U_a$, and contains the planes $\langle p,x_i\rangle$. Every four full sites span dimension $11\le3+4\cdot2$, so equality forces each full intersection with $W_0$ to have dimension exactly two. On a full half the preimages of the four planes have total dimension eight. Their syndrome sum has rank at most three, so its kernel already equals $K_I$.

#### A six-dimensional calculation

Project to $Q=D^*/W$ and omit $a$. Any three of the remaining seven images span $Q$, by adjoining $a$ before projection. Each remaining full image has dimension at most two, by $\langle p,x_i\rangle$ in the one-outsider case and $W_0$ otherwise. Any three full images therefore have dimension two each and form a direct sum. Every other image has dimension two or three by adjoining two full images. Repetition is impossible since two equal images together with another full plane cannot span six dimensions. Here the four fixed full images exist because $f-1\ge4$.

Choose four full images. In $Q=(\mathbb{F}_2^2)^3$ take the first three as coordinate planes and the fourth as the diagonal since its projection to each summand is invertible by the three-image condition. Enumerate all $651$ planes and $1395$ three-spaces. Retain a space if it spans $Q$ with every pair from the four fixed planes. This leaves two planes and $96$ three-spaces. For every unordered triple of these $98$, require every pair from the triple to span $Q$ with each fixed plane, and require the triple itself to span $Q$. The counts by number of additional planes $0,1,2,3$ are $(6364,0,0,0)$. This proves $f=5$ under our assumption $f\ge5$, and every remaining nonfull site has rank three.

#### The isotropy constraint

Let $F_i:E_i\to Q$ be the projected map, and $J$ the standard four-dimensional symplectic matrix. If $G_i$ is the site block of a generator matrix for $D$, then $s_i=G_iJ$ in dual coordinates. Since $\sum_i G_iJG_i^{\mathsf T}=0$, we have

$$
\sum_i F_i J F_i^{\mathsf T}=0,\qquad F_a=0.
$$

For a full $i\ne a$ put $R_i=\ker F_i$. Call the plane $R_i$ active if its restricted form has rank two. The alternating matrix in the sum has the rank of the restricted form on $R_i^\perp$ because $\operatorname{im}(JF_i^{\mathsf T})=R_i^\perp$. Thus it is zero for an isotropic $R_i$, and otherwise the unique nonzero bivector of $\operatorname{im} F_i$. For each rank-three image it has rank two since the perpendicular of a line is a hyperplane with radical that line. Its possibilities lie among the seven nonzero bivectors of the image. These are $uv^{\mathsf T}+vu^{\mathsf T}$, one per plane $\langle u,v\rangle$ in that image.

For each of the $6364$ triples, take the $7^3$ choices on the three nonfull sites and compare their sum to the $16$ subset sums on the four fixed planes. By number of active planes $0,1,2,3,4$, the counts of matches are $(48,0,360,144,0)$. In particular one and four are impossible. The counts refer to projected assignments only.

#### The logical rank constraint

Let $S=T^c$. The singleton letters on $S$ have commuting independent logical images $v_1,v_2,v_3$ by distance. For each witness used, a half meeting it off zero must contain each $v_i$ on one side or the other, i.e. in $h\cup h^\perp$. These sides need not be the same. Write $H$ for the $352$ admissible halves obtained from H2. For each $h_0\in H$, take the unordered independent orthogonal triples in $h_0$. For each $r\in\{1,3\}$ require the existence of an $h\in H$ with $h\cap\Lambda_r\ne0$ and all three labels in $h\cup h^\perp$. The two choices of $h$ may differ. Of $348544$ initial incidences $(h_0,\text{triple})$, the numbers retained by rank $0,2,4$ of $h_0$ are $(3648,4160,0)$. Thus every $A(S\cup\{i\})$, $i\in T$, has rank at most two. The same holds for $K_{T\setminus\{i\}}$ by duality.

#### Distance test

Fix a nonzero singleton label $v$ on $S$. If $v$ has representatives $u_i$ on several $T\setminus\{i\}$, each uses all four sites because adding the original singleton gives a nonzero check. For $i\ne j$ the words $u_i,u_j$ have different supports, so their sum is a nonzero check supported on $T$. They differ at every site of $T$. Thus four such representatives sharing a site cannot all take values in one plane there.

#### One outsider, $c=4$

For $i\in C$ let $p_i$ be the letter of syndrome $p$ on $i$, extended by zero, and let $b_i$ be the pair word of syndrome $x_i$ on $i,a$. For distinct $i,j,k\in C$, the half on $i,j,k,a$ has basis

$$
p_i+p_k,\quad p_j+p_k,\quad b_i,\quad b_j,\quad b_k.
$$

Independence follows from the two independent letters at each of $i,j,k$. If $R_i,R_j$ are active, the first two commute and their pairings against $b_i,b_j$ form an identity matrix. This gives rank at least four. Exactly one active plane was excluded by isotropy, so none is active.

The three singleton words and the even sums of the four $p_i$ span a six-dimensional commuting physical subspace of $K$ on seven sites, using one fixed letter per site. Its intersection with $D$ has dimension at most one. Two independent checks and their sum would have total weight at least $15$ and at most $2\cdot7$. The logical image is therefore Lagrangian, say $G$. Each $b_i$ commutes with this subspace by inactivity, so $[b_i]\in G^\perp=G$. The displayed bases give $A(T\setminus\{i\})=G$ for all four $i\in C$. The $b_i$ commute pairwise and overlap only at $a$, so their letters there span an isotropic space of dimension at most two. The four representatives of a singleton in these halves contradict the distance test at $a$.

#### Two outsiders, $c=3$

Set $R_i=s_i^{-1}(W_0)$ on all five full sites. For either choice of omitted outsider $a$, $W_0\subset U_a+\langle p\rangle$ and the other four $R_i$ equal the quotient kernels by dimension. All full half words use these planes by the common-plane argument.

If all five planes are active, omitting either outsider violates the isotropy count. With three or four active planes, take three active and one inactive. Projecting this half kernel onto the three active planes is injective, since a full singleton kernel is zero. The resulting hyperplane in a symplectic six-space has rank four, and the omitted inactive component contributes no pairing. With two active planes, two of the three inactive image planes in $W_0$ must be distinct because otherwise any other plane meets their common plane in a point of multiplicity at least four. The two distinct planes span $W_0$, so the half with them and both active sites projects onto both active planes jointly, again giving rank four. With one active plane, omit an inactive outsider, contradicting the count for one active plane. With none active, every full half is Lagrangian and equals its complementary logical image. Hence it contains each singleton label. Fix $j\in T$. The four halves $T\setminus\{i\}$ with $i\ne j$ violate the distance test at $j$, where the letters all lie in $R_j$. This exhausts $f=5$.

∎

#### A geometric check on the cases $f\ge6$

In the coordinates above, a fifth plane must have the form $(x,\alpha x,\beta x)$. Both matrices are invertible and so are $\alpha-I,\beta-I,\alpha-\beta$. The only two invertible two-by-two binary matrices without a fixed nonzero vector are the two order-three matrices. Thus the only possibilities are the two orders of this pair. Identifying each binary plane with $\mathbb{F}_4$, the two matrices act by multiplication by the two primitive elements. The resulting six planes have any three independent, by the coordinate and difference tests above (for the two new planes and the diagonal this is the Vandermonde determinant on the three nonzero elements). Seven planes are impossible.

Modulo any one of the six, the other five form a spread of the four-space, partitioning the $15$ nonzero points. A further image of dimension at most three cannot span with all five. A plane must miss every member to do so, and a three-space contains a member, since its seven points split as $3+1+1+1+1$. This excludes six planes and another space.

Suppose five planes are present, with $E$ the unused sixth plane. For each of the two remaining spaces $Y$, quotient by each present plane $P_i$. The image of $Y$ must have dimension three (a plane disjoint from the other four spread members could only equal the image of $E$, and the two extra images must jointly span). Indeed a three-dimensional extra image must contain the image of $E$ by the spread count, so neither extra image could be that plane. Thus $Y$ misses each present plane. Count incidences of nonzero points of $Y$ with sums of two of the six planes. Each $P_i+E$ contributes three points and each $P_i+P_j$ contributes one, giving $25$. A point of $E$ lies on five sums. A point outside all six lies on three, since for each choice of a first plane the spread determines a unique second plane and each pair is counted twice. If $e$ is the number of points of $Y$ on $E$, then $25=21+2e$ with $e\in\{0,1,3\}$, impossible. This excludes five planes and two further spaces.

## 6. Lower bound for all weights

### Theorem 6.1

Under the distance condition and H2, incidence for witnesses $1,2,3$ and any two from $4,5,6$ implies $f\ge5$.

**Proof**

Suppose $f\le4$ and choose any four singleton-bearing sites $S$ with complement $T$. Renumber $S$ as $0,1,2,3$ and let $\rho_S$ denote restriction. Choose one nonzero singleton letter $e_i$ at each $i\in S$ and denote its class by $v_i$. These four classes are independent by check distance, and orthogonal by disjoint support. A Lagrangian witness $\Lambda$ satisfies $\dim(\Lambda\cap h)=\dim(\Lambda\cap h^\perp)$ for any logical five-space $h$, by taking the perpendicular of $\Lambda+h$. Thus each $v_i$ belongs to the three-witness pool $S_1$. Require a common containing half and, for each witness, a half $h$ meeting it off zero with every $v_i\in h\cup h^\perp$.

**Step 1 (rigidity and singleton dimension)**

For the first three witnesses the $656$ surviving quadruples have only Lagrangian containing halves. In particular $A(S)=A(T)$ is Lagrangian. If a site $i$ has a second independent singleton letter with class $y$, then $y\notin\operatorname{span}(v_r:r\in S)$ by injectivity on $S$. Both $y$ and $y+v_i$ belong to $S_1$, and $y$ is orthogonal to all four labels since they lie in the Lagrangian $A(S)$. Require also a common half containing the four labels and $y$. There are $4608$ such marked choices of quadruple, $i$ and $y$, counting $y$ and $y+v_i$ separately. For each of the first three witnesses repeat the cut test, now requiring $\langle v_i,y\rangle\subset h$ or $\langle v_i,y\rangle\subset h^\perp$, since these classes originate on the same site. No marked choice survives (`check.py`). Thus $\dim K_{\{i\}}=1$ for every $i\in S$. This step places no restriction on the minimum weight of a lift of a label in $W$.

**Step 2 (Codimension-$1$ physical check lift $\Phi$)**

Let $E_S = \bigoplus_{i \in S} e_i^\perp \subset \mathbb{F}_2^{16}$ ($\dim E_S = 12$) with radical $R_S = \langle e_0,e_1,e_2,e_3\rangle$ ($\dim R_S = 4$). Since $e_i \in K_{\{i\}} \subset D^\perp$, the restriction $\rho_S(D)$ lies in $E_S$. By (2), $\ker(\rho_S) = D_T = \{0\}$ ($|T| = 4 < 5$), so $\dim \rho_S(D) = \dim D = 11$. By Lemma 1.1, $\dim K_S = 5$, so $K_S = R_S \oplus \langle u_S\rangle$ for some $u_S \in K_S \setminus R_S$. Because $A(S)$ is Lagrangian, $\langle K_S, K_S\rangle_S = 0$, so $u_S \in E_S \setminus R_S$. Since $u_S \in D^\perp$, $\rho_S(D) \subseteq u_S^\perp \cap E_S$, and comparing dimensions ($11 = 12 - 1$) yields $\rho_S(D) = u_S^\perp \cap E_S$. Thus every $x \in u_S^\perp \cap E_S$ lifts to a unique check $d(x) = (x, \Phi(x)) \in D$ with $\operatorname{wt}_S(x) + \operatorname{wt}_T(\Phi(x)) \ge 5$ for all $x \ne 0$.

**Step 3 (Active site and exact local image $W_{i,j} = Q_{i,j}^\perp$)**

Since $u_S \notin R_S$, there exists an active site $i \in S$ with $u_S|_i \notin \langle e_i\rangle$ (indeed, at least two such sites exist, because if $u_S$ were supported on a single site modulo $R_S$ then $\dim K_{\{i\}} \ge 2$). Fix such a site $i$. The single-site subspace $P_i := e_i^\perp \cap u_S^\perp = \langle e_i, b_i\rangle \subset \rho_S(D)$ has dimension $2$, and every nonzero $x \in P_i$ has $\operatorname{wt}_S(x) = 1$, forcing $\operatorname{wt}_T(\Phi(x)) = 4$. Thus for every $j \in T$, $Q_{i,j} := \Phi(P_i)|_j = \langle \Phi(e_i)|_j, \Phi(b_i)|_j\rangle \subset \mathbb{F}_2^4$ has dimension $2$ and $\dim Q_{i,j}^\perp = 2$. For the $4$-site half $I = (S \setminus \{i\}) \cup \{j\}$, the site-$j$ restriction $\pi_j : K_I \to \mathbb{F}_2^4$ has kernel $K_{S \setminus \{i\}} = \langle e_r : r \in S \setminus \{i\}\rangle$ of dimension $3$ (as $u_S|_i \notin \langle e_i\rangle$), so $W_{i,j} := \pi_j(K_I)$ has dimension $5 - 3 = 2$. Since every $u \in K_I$ vanishes on $i$ and commutes with $d(P_i) \subset D$, $W_{i,j} \subseteq Q_{i,j}^\perp$, and dimension equality ($2 = 2$) forces $W_{i,j} = Q_{i,j}^\perp$.

**Step 4 (a uniform coordinate)**

Call $i$ uniform if there exists a $k\in S\setminus\{i\}$ such that $v_k\in h^\perp$ for every $h\in H$ containing the other three $v_r$ ($r\ne i$) and orthogonal to $v_i$. The finite calculation in `check.py` gives the following distributions, counting unordered quadruples by number of uniform indices.

| Additional witnesses beyond $1,2,3$ | Total | Two | Three | Four |
| --- | --- | --- | --- | --- |
| None | 656 | 80 | 272 | 304 |
| $4,5$ | 144 | 0 | 48 | 96 |
| $4,6$ | 144 | 0 | 48 | 96 |
| $5,6$ | 192 | 0 | 32 | 160 |
| $4,5,6$ | 80 | 0 | 0 | 80 |

Thus at least three indices are uniform. At least two are active, so fix one that is both, with the same $k$ for all $j\in T$. Take $h=A((S\setminus\{i\})\cup\{j\})$. It meets the conditions by disjoint support from $e_i$ and containment of the other three singletons. Every word on this half in $K$ pairs trivially with $e_k$. It also commutes with the check $(e_k,\Phi(e_k))$. Thus $\Phi(e_k)|_j\perp W_{i,j}$ and so $\Phi(e_k)|_j\in Q_{i,j}$. These four letters are nonzero by distance. Those of $\Phi(e_i)$ differ from them in at least three positions, by the same test on $e_i+e_k$. At each of these positions $\Phi(e_k)$ equals either $\Phi(b_i)$ or $\Phi(b_i+e_i)$ locally. One choice occurs at least twice. Adding $e_k$ to that choice produces a nonzero input of weight two whose image under $\Phi$ has weight at most two. The resulting check contradicts (2).

∎

## 7. The Clifford family and its purity gap

We now drop H2 and return to arbitrary Clifford encodings.

### Proposition 7.1 · Four-site purity gap for the Example 73 encoding family

Let $\rho_I$ be a four-site reduction of Example 73 encoded by the binary eleven-check model with minimum check weight at least five. Then $256\operatorname{Tr}(\rho_I^2)-1\in\frac18\mathbb{Z}_{\ge0}$. If $\rho_I$ is not maximally mixed, then $\operatorname{Tr}(\rho_I^2)\ge9/2048$ and the Rényi-2 deficit from eight bits is at least $\log_2(9/8)$.

**Proof**

With $w(q)=32|\langle f|P_q|f\rangle|^2$, Pauli orthogonality gives

$$
256\operatorname{Tr}(\rho_I^2)-1
=\frac1{32}\sum_{q\in A(I)\setminus\{0\}} w(q).
$$

Indeed any Pauli outside $K$ anticommutes with a check, and the map $K_I\to A(I)$ is injective by distance.

Here is a small finite certificate using only $1024$ evaluations. Write $\omega=e^{\pi i/4}$ and $f(t)=\omega^{p(t)}/\sqrt{32}$ as in (1). For $q=a+32b$, compute

$$
w(q)=\frac1{32}\left|\sum_{t=0}^{31}
\omega^{p(t)-p(t\oplus a)+4(b\cdot t)}\right|^2
$$

by reducing powers via $\omega^4=-1$. The values $0,1,2,4,8,32$ have multiplicities $475,256,224,64,4,1$. Write $w\equiv b_0+2b_1\pmod4$ with Boolean bits $b_0,b_1$. The algebraic normal forms satisfy

$$
b_0=(q_0+q_1)(q_3+q_4),\qquad \deg b_1=4
$$

over $\mathbb{F}_2$, numbering bits from zero. To reproduce, start with each bit's truth table and, for $j=0,\ldots,9$, XOR entry $m\oplus 2^j$ into entry $m$ whenever bit $j$ of $m$ is set. The nonzero masks for $b_0$ are $9,10,17,18$ and the monomial counts for $b_1$ in degrees $1,2,3,4$ are $3,15,19,3$, with zero in all other degrees. The script `purity.py` computes this certificate.

On a five-space, the two linear equations making $b_0=1$ have either no solutions or a multiple of eight solutions. The restriction of $b_1$ has degree at most four in five coordinates, so every monomial has even weight. Its sum is even. Consequently the sum of $w$ is divisible by four. Removing $w(0)=32$ preserves this divisibility.

∎

### Theorem 7.2

For any sixteen-qubit Clifford $U$, the state $U(|f_{73}\rangle\otimes|0\rangle^{\otimes11})$ on eight pairs of qubits has at least one four-site reduction of purity at least $9/2048$.

**Proof**

If a nonzero check has weight at most four, a half supporting it has purity at least $2/256$, since the identity and the check each contribute one to the squared Pauli sum. Otherwise suppose H2 holds. Theorem 6.1 gives $f\ge5$. Theorem 3.1 and the corollary to Theorem 4.1 supply (P) and (N). Theorem 5.1 implies $f\le4$, a contradiction. Thus H2 fails, so some four-site reduction is not maximally mixed. The purity gap gives the assertion.

∎

An equivalent statement permits any pure eleven-qubit stabilizer ancilla, since its preparation can be absorbed into the Clifford. This says nothing about general unitaries or other logical inputs.

#### Verification status

The proof uses the published additive stabilizer exclusion. Appendix A gives an additional finite check of the precise binary statement used here. Python and C++ programs perform the exhaustive searches. The Lean files cover selected finite statements, including computations with native evaluation. They do not prove the entire physical reduction or the final theorem. The supplement records axiom dependencies, independent checks, tests on synthetic catalogues and restart instructions.

The companion supplement contains the manuscript sources, proof programs, comparison logs and instructions for a resumable replay. Its README maps each claim to the corresponding computation. The older joint-map search is included as a comparison and shares its initial enumeration with the affine search.

#### Contributions and AI assistance

Dylan Taylor directed the research. OpenAI Codex assisted with mathematical analysis, programming, independent enumeration and manuscript preparation. Model reviews with Claude, Gemini and Grok informed the revisions. The geometric argument in Section 5, the extra stabilizer computation and the design of the planted controls draw on the Claude reviews. These checks share mathematical reductions with the main proof. Agreement between programs does not exclude a common error in those reductions.

## Appendix A. An independent finite check of the stabilizer exclusion

We give a finite check of the additive exclusion used in Section 1. The published result of Ball, Moreno and Simoens has priority. This calculation uses a different parametrization and does not require the classification of shorter codes.

**Systematic form.** Suppose a binary isotropic space of dimension $16$ on eight symplectic four-spaces has minimum site weight at least five. Projection onto any four sites is bijective. In row coordinates a word therefore has four inputs and four outputs,
$$
 y_j=\sum_{i=1}^4 x_i A_{ij}\qquad (j=0,1,2,3),
$$
where output $j$ denotes site $5+j$. Every square block minor of the array is invertible. Indeed, fix the inputs outside the selected rows and solve for the remaining inputs from the same number of selected outputs. In particular each block is invertible. Independent changes of input coordinates normalize the first column to identities, and changes of the other output coordinates make the first row identities. These changes preserve site weight. The local forms become arbitrary nonsingular alternating matrices.

Write $W_j$ for the four output forms. Orthogonality of two different input rows requires
$$
 \sum_{j=0}^3 A_{ij}W_j A_{i'j}^{\mathsf T}=0\qquad (i\ne i').
$$
For a single row the corresponding sum must equal its nonsingular input form. Thus $\sum_j W_j$ is nonsingular. Of the $28^4$ possible ordered output tuples, $268\,800$ satisfy this condition. Simultaneous congruence by $\mathrm{GL}(4,2)$ preserves normalization and acts on blocks by conjugation. All $28$ possible first forms are equivalent since each admits a symplectic basis. The normalized arrays remain normalized because simultaneous changes send every identity block to itself. Fixing one leaves a group of order $720$. The program generates all images under this group and checks the orbit-stabilizer identity for each representative as well as coverage of the full list. There are $72$ orbits.

**Generating rows.** A second row has the form $(I,A,B,C)$. The matrices $A,B$ and their differences from $I$ must be invertible, as must $A+B$. There are $5\,824$ possible individual choices before the pair condition. Orthogonality to the first row fixes
$$
 C^{\mathsf T}=W_3^{-1}(W_0+W_1 A^{\mathsf T}+W_2 B^{\mathsf T}).
$$
Check the same nonsingularity tests for $C$ and the resulting input form. This gives $1\,960\,192$ rows before taking representatives under the stabilizer of the ordered tuple. Each element fixing the tuple conjugates every block of the array at once and preserves all tests. Thus any extension of a second row maps to an extension of its lexicographically least conjugate. We reduce only this row and leave the remaining rows unrestricted within the tests.

For a third row $(I,D,E,F)$, choose $D$ as above and require $D+A$ invertible. Eliminating $F$ from the two cross equations gives
$$
 (B+C)W_2 E^{\mathsf T}=(I+C)W_0+(A+C)W_1D^{\mathsf T}.
$$
The coefficient is invertible. This determines $E$ and then $F$. Apply the single-row tests and require every two-by-two block minor between rows two and three to be invertible. For blocks $U,V$ above $U',V'$ this last test is invertibility of $V'+U'U^{-1}V$. These are necessary conditions. No sufficiency of the small minors for an eight-site solution is assumed.

**Two terminal checks.** The program obtains $32\,536$ compatible ordered pairs of added rows, counted after reducing the second row only. Set the fourth input to zero and omit that site. The remaining $12$ input bits would generate a seven-site subspace of minimum weight at least five. Enumerating its $4\,095$ nonzero inputs in binary reflected Gray order gives minimum weight **four for every pair**. This alone is a contradiction. As a second check, a fourth row would give two distinct compatible neighbors of the selected second row that are compatible with each other. No such pair of neighbors occurs. The count refers to intermediate arrays. Several can describe equivalent codes.

The six-site control uses three inputs and three outputs. The same normalization yields $11$ form orbits and $211$ compatible pairs after the analogous reduction. In each orbit one example is checked directly for isotropy and minimum site weight four. The control tests acceptance on a smaller instance. The eight-site exclusion uses the complete enumeration above.

## References

[1] S. Ball, E. Moreno and R. Simoens. Stabilizer Codes Over Fields of Even Order. IEEE Transactions on Information Theory 71 (2025), 3707–3718. [doi:10.1109/TIT.2024.3454480](https://doi.org/10.1109/TIT.2024.3454480) [arXiv:2401.06618v2](https://arxiv.org/abs/2401.06618v2).

[2] A. J. Scott. Multipartite entanglement, quantum-error-correcting codes, and entangling power of quantum evolutions. Physical Review A 69 (2004), 052330. [doi:10.1103/PhysRevA.69.052330](https://doi.org/10.1103/PhysRevA.69.052330) [arXiv:quant-ph/0310137](https://arxiv.org/abs/quant-ph/0310137).

[3] S. Gupta, U. Kandpal, A. Paul, A. Shankar, A. Lakshminarayan and S. Dhomkar. Reinforcement Learning Framework for Discovering Maximally Entangled States. Preprint (2026). [arXiv:2612.03319](https://arxiv.org/abs/2612.03319).

[4] E. M. Rains. Quantum shadow enumerators. IEEE Transactions on Information Theory 45 (1999), 2361–2366. [arXiv:quant-ph/9611001](https://arxiv.org/abs/quant-ph/9611001).
