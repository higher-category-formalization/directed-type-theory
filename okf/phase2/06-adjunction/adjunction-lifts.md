---
type: research-note
title: "A2. Coherent extensions and their fibers"
---

[Phase II](../index.md) · [Higher adjunction coherence (A2)](index.md) · Next → [adjunction-comparison](adjunction-comparison.md)

# A2. Coherent extensions and their fibers

## 1. The categorical construction

Use any simplicial category $\mathcal K$ whose homs are quasicategories, including any infinity-cosmos. Fix objects $A,B$, with $f:A\to B$ and $u:B\to A$. Only the four homs on the two labeled objects need be small in the chosen universe. The walking adjunction $\mathrm{Adj}$ is countable. Work with simplicial functors out of its subcomputads, with objects fixed. A parameter simplex acts in every hom simultaneously, by pointwise composition. Thus these are Riehl–Verity icons. Take cores for spaces of choices and strict fibers for specified generators when the restriction is a fibration. No type-theoretic universe, choice of representatives natural in $\mathcal K$, pointwise detection or strict pullbacks in $\mathcal K$ are required. The external simplicial model uses ordinary classical foundations with choice.

Denote by $Z$ the full diagram space with $f,u$ fixed, by $D,H$ the spaces for the generators of Adjunction §1 interpreted in these homs. In a hom-quasicategory the square of the counit means enriched composition of the two copies, on the product of simplices. The two simplices on its halves are composites with degeneracies. In the walking 2-category the two chains of three arrows of §1 compose in successive pairs to the identity on $fu$ and the horizontal double counit respectively, by triangles and interchange. Their common $013$ face is thus the triangle from $f\eta u$ through the double counit to $\epsilon$. This identifies precisely the generators of Riehl–Verity Examples 3.1.11 and 4.2.5 with those of Definition 11.3 in Riehl–Shulman, exchanging object names as needed. The walking homs are nerves and are freely generated **as a computad** on the nondegenerate atomic simplices, including many further generators. We impose no extra strict equations on the images of atomic fillers.

Write $U,C$ for the subspaces of the unit and counit spaces consisting of representatives which serve in some adjunction of these fixed functors in $h_*\mathcal K$ (apply homotopy category in each hom). They are unions of components. Write $P_\alpha,P_\beta$ for the data in $U\times C$ with the indicated one triangle. Write $T_\alpha,T_\beta$ for their fibers over a pair. The unqualified $D$ already lands in $U\times C$.

**Restriction theorem.** The maps

$$
 Z\longrightarrow H\longrightarrow P_\beta\longrightarrow C
$$

are trivial Kan fibrations. Also $Z\to U$, $Z\to P_\alpha$ and $P_\alpha\to U$ are trivial Kan fibrations. In particular $H\to D$ need not be trivial. If just $f$ is fixed and admits a right adjoint the entire space allowing $u$ to vary is contractible, and dually for $u$.

**Proof.** For a relative subcomputad inclusion restriction of icons is a categorical fibration by Riehl–Verity 4.4.2 for a map to the terminal category. Equivalently, each new generator pulls back the restriction of a power along a simplex boundary, with lower faces already given, and one takes towers. On cores these give Kan fibrations. For fixed 0-generators the actual icon fiber is Kan. Indeed a transformation evaluates to identities there, hence is invertible on all vertices of every generating simplex. One can use 4.4.4 with the locally conservative quotient to homotopy categories. In that quotient an icon with identity components on the generators of degree zero is an identity, since every natural transformation in an ordinary functor category is determined by its components. The transformation is therefore invertible upstairs. The whole strict fiber lies in the core of the source. It is the fiber of the restriction on cores, which is Kan by Joyal–Tierney 1.16. Consequently these strict fibers also compute the corresponding fibers of cores. Restrictions to the stated unions of components retain fibrancy. For instance a unit completing a chosen counit is necessarily in $U$ if a $\beta$ is supplied, since in the homotopy 2-category whiskering the first triangle for an existing unit with this second triangle identifies the two units. Explicitly if $\eta_0$ works, then

$$
 \eta=u\epsilon f\cdot\eta_0uf\cdot\eta
      =u\epsilon f\cdot uf\eta\cdot\eta_0=\eta_0
$$

with composition here read right to left.

The subcomputads generated successively by $\epsilon$, $\beta$, $(\omega,\tau)$ and all of $\mathrm{Adj}$ are parental. This means every nonfillable atomic generator has its designated fillable parent present, as in 4.2.1–5. In particular $\alpha$ has parent $\omega$ and $\mu$ has parent $\tau$. For nested such stages containing $f,u,\epsilon$, with the latter an adjunction counit, Proposition 4.4.7 gives contractible Kan fibers. Its relative mechanism matters here. The filtration of 4.2.15 adds inner horn fillers or the outer lift at the universal counit with its missing generator. The latter is the relative terminal-object lifting problem in 4.3.6. Theorem 4.3.8 solves these against local isofibrations. In a fiber, extend a parameter from a simplicial subset to a larger set by applying that theorem to restriction of enriched powers, a local isofibration by cartesian closure of the Joyal model structure. The fixed smaller diagram becomes constant in the new parameter, hence still has an adjunction counit. This gives the boundary lifting property, explaining the strength of the fiber assertion. For the moving stages fibrancy and contractible fibers now give trivial fibrations. Reverse the hom-quasicategories and exchange the two adjoints for the other assertions. The walking adjunction is carried to itself with this relabeling by its free 2-category property, and the reversed $\beta$ becomes $\alpha$. Reversing simplex orders reverses the icon parameters too, preserving spaces up to the corresponding opposite. Finally the case of just $f$ is Theorem 4.4.18, where $u$ is allowed to move. This proves the theorem.

## 2. Which data can be prescribed?

All fibers below are homotopy fibers. For the computad restrictions the strict models just proved give the same answers. Write $C(c,c')$ for the path space in $C$. We obtain the following graph description.

$$
 (Z\to U\times C)\simeq (\mathrm{graph}(t):U\to U\times C),
 \qquad t:U\simeq C.
$$

Construct $t$ by taking a section of $Z\to U$ and restricting to $C$. Such sections have contractible space by the trivial fibration property. The map is an equivalence since $Z\to C$ is one. The same graph describes $P_\alpha,P_\beta$, compatibly by restriction from $Z$.

Consequently the full lift space at a pair $(\eta,\epsilon)$ in $U\times C$ is

$$
 W=C(t\eta,\epsilon).
$$

Each $T_\alpha,T_\beta$ is equivalently $W$, by the two restriction maps from this very fiber. Outside $U\times C$ there are no full lifts. With the pair fixed, the comparison to $D$ is the diagonal $W\to W\times W$ in those coordinates, since the two triangles in $D$ are independent. Thus given both triangles $a,b$, with corresponding paths $w_a,w_b$, the answer is

$$
 \mathrm{Path}_{W}(w_a,w_b).
$$

Indeed a point of the diagonal fiber is a point of $W$ with paths to both specified points. Contract the point together with the first path. This also gives a direct computational rule. Extend $b$ using the parental theorem, read its resulting $\alpha$, and take a path from $a$ to this resulting triangle relative to every edge. The auxiliary extension with $b$ alone is contractible. Equivalently compare the two pastings by extending to $\mu,\omega,\tau$ as in §3 below. No lifting condition can be dropped from this path test. If nonempty the space is equivalent after a choice of basepoint to $\Omega^2(C,\epsilon)$, with $W$ itself equivalent to $\Omega(C,\epsilon)$ after a choice of path. A prescribed single triangle over eligible representatives always has contractible full completion. For arbitrary representatives and a single triangle one must still check eligibility, equivalently existence of the other triangle.

In $h_*\mathcal K$ a 2-cell is a component of its fixed-endpoint arrow space. Indeed equality there is represented by the triangle relation with an identity side, equivalently homotopy rel endpoints. Any pair of representatives of the two classes of an adjunction admits triangle simplices, since composition can be represented by an inner filler and the diagonal can be changed within its component by boundary fibrancy. Thus fixing only the two compatible classes gives the corresponding **component** of $U$ by the graph description, fixing one actual representative and the other class gives a contractible space, fixing both representatives gives $W$. With no classes specified and both functors fixed the answer is $U$, possibly empty. If only existence of a lift of the adjunction in the homotopy 2-category is needed, one may choose either triangle freely and extend. This explains precisely what the earlier class computation could recover.

**Existence versus a choice, at one test.** For actual eligible representatives, compatibility of $[\eta],[\epsilon]$ means that their two composites satisfy the triangle identities in the homotopy 2-category. Equivalently $[t\eta]=[\epsilon]$ in $\pi_0 C$. Indeed compatibility supplies a $\beta$ as above and hence a point of $W$ by the single-triangle equivalence. Conversely a path in $C$ gives a full lift by the graph calculation, so both equations hold. This settles existence while leaving the triangles free.

Now fix $a,b$ as well. The equations just discussed already hold. The additional existence test is

$$
 [w_a]=[w_b]\quad\mathrm{in}\quad\pi_0 W .
$$

The two points here use the same comparison from the full fiber. The diagonal calculation proves both implications since components of a space identify exactly the points joined by paths. A chosen completion corresponds up to equivalence to a **path** in $W$ between those points. Even the component of that path need not be determined by the equality above. The restriction fibration realizes this calculation with the original vertices, edges and triangle simplices fixed. Comparison §§1–3 identify this fiber in the transposing presentation, where the fixed-endpoint space for the two whiskered laws is the space of homotopies from $\psi\phi\psi$ to $\psi$.

## 3. Higher prescriptions and relative images

Here is another model of the obstruction that works directly on the tetrahedra without choosing a graph inverse. Fix $D$ and let $M$ be the space of triangles of the shape of $\mu$ with all edges fixed. For $\omega$ fix all faces except $013$ and do the same for $\tau$. The resulting two spaces $O,N$ each contract by the inner horn test (missing face 2). Their evaluations to $M$ are fibrations by full boundary restriction. Thus

$$
 H_D=O\times_M N \simeq \mathrm{Path}_M(m_\omega,m_\tau),
$$

where the two endpoints are the faces of any centers. If $\mu=m$ is also prescribed the answer becomes the product of the two path spaces from these endpoints to $m$. If $\omega$ is fixed as well only the second path space remains. If all three simplices are given with their actual boundaries, the remaining extension is contractible. The same proof works on vertical section spaces. Together with the prism calculation this compares the *specific* path test on transpose homotopies with the one in the walking adjunction. It does not identify unrelated choices of paths by fiat.

Here are general extension rules, including a specified image under a simplicial functor $J:\mathcal K\to\mathcal L$.

1. Fix a small subcomputad $S$ containing both 0-generators. Let $X_S$ be its space and $r:Z\to X_S$ restriction. A point $x$ has extension space the fiber $Z_x$. If a full target diagram $y$ and an identification of its restriction with $Jx$ are prescribed, transport $y$ to that fiber. The answer is

$$
 \mathrm{fib}_y(Z_x\longrightarrow Z'_{Jx}).
$$

This follows by associativity of homotopy pullbacks. A prime denotes the target. For a parental stage containing the counit and eligible data this is contractible. For both triangles this is the fiber of the map on the two path tests, using centers mapped by $J$. With a local isofibration and strictly matching data these are also strict lifts by the Leibniz fibration of 4.4.2. For locally trivial fibrations the Leibniz map is trivial for *any* such inclusion. Transpose each new cell against a parameter boundary to obtain a mono in the hom and lift. This proves that stronger statement without a parental condition.
2. For a general partial diagram one may compute without a preexisting full lift. Adjoin all missing nondegenerate atomic generators in order of dimension. At each extension the boundary map to the appropriate hom is already prescribed. The test for a generator of dimension $n$ is whether that boundary belongs to the image on components of

$$
 J_0(V^{\Delta^n})\longrightarrow J_0(V^{\partial\Delta^n}),
$$

where $V$ is the hom and $J_0$ denotes core. Keep the whole fiber, taking products for simultaneous cells. This test is sufficient at that stage by Kan fibrancy. For a fixed image use the corresponding Leibniz map, or derived pullback when necessary. The tower limit computes the full space because every simplex is a composite of degeneracies of these generators and faces have been imposed. Restriction maps are fibrations so the tower computes the homotopy limit. A compatible branch is required at infinity. Nonemptiness at every finite stage alone is no substitute.
3. For a space of prescriptions $q:X\to Y$ replace $q$ by its mapping path fibration. For a simplex family in $Y$ with lifts on the boundary the answer is the space of sections of its pullback extending that boundary. Trivialize over the simplex up to equivalence by contraction to a vertex and path transport. For dimension $n\ge1$ extension amounts to nullhomotopy of the transported boundary in the fiber $V$, meaning a path between its ends for $n=1$. At a chosen extension the space is equivalent to $\Omega^n V$ there. Indeed restriction of maps from the disk to the sphere is a fibration, and the chosen extension contracts the boundary to a constant, where the fiber is the based mapping space from the quotient sphere. For $n=0$ use $V$. Cellular attachment gives arbitrary simplicial parameter pairs. These rules apply also to prescribed comparisons between lifts, iterated paths and any mixed system formed by homotopy pullback. In particular, under an equivalence of spaces the space of lifts **including the identification with a specified image** is contractible, also relative to matched boundaries. An arbitrary square of comparisons requires the fiber rule of part 1.

## 4. Parameters and transport

All restriction maps above are natural for enriched functors. If equivalences $s:f\to f'$ and $v:u\to u'$ vary the functors in the cores, transport sends the unit to $(v*s)\eta$ and the counit to $\epsilon(s*v)^{-1}$, where $*$ is horizontal composition in written functor order and the displayed formulas include coherent choices of composites. Indeed an edge of the icon projects to squares on the unit and counit with exactly these sides, and the other side identity. Lift it from a chosen full diagram by restriction to the 0-generators on cores. The space of such lifts with initial value fixed is contractible by the endpoint inclusion. Higher simplices give the same transport with all composition coherences by horn lifting. Prescribing the end as well is a boundary problem of §3. This proves transport of the actual unit and counit, including the square data, without asking a general noninvertible change of functors to transport an adjunction.

For a coherent diagram of tests and restriction functors use the homotopy limit of these space diagrams. All graph formulas are spans of natural projections, hence survive such limits, as do the fiber formulas for compatible specified data. Explicitly, take the limit of the pointwise pullback defining the fiber and interchange limits by their mapping property. A pointwise equivalence is invertible as a natural transformation, so a coherent input with objectwise contractible completion spaces has contractible coherent completions. With two prescribed witnesses one needs a path of the two **sections** in the corresponding family of spaces. Having only their components separately at each test loses the transition data. In a directed parameter one may instead require an adjunction in a particular category of diagrams over that parameter. Apply the theorem in its enriched mapping objects when locally quasicategorical. This uses the transformations over the whole diagram. It does not follow from a list of objectwise classes. The next note realizes these distinctions with concrete substitutions.

More explicitly, for a small indexing category $S$ of coherent tests (possibly an infinity-category), fix coherent representatives and both witnesses. Write $W_s$ for the spaces of §2 in the graph coordinates, using the natural span to obtain these coordinates coherently. The two witnesses give points $w_a,w_b$ of $W_S=\lim_{s\in S} W_s$. Then

$$
 \lim_{s\in S}\mathrm{Path}_{W_s}(w_{a,s},w_{b,s})\simeq\mathrm{Path}_{W_S}(w_a,w_b).
$$

Indeed the endpoint pullback commutes with the limit, as does taking maps out of the interval. Existence is thus equality in $\pi_0 W_S$. Equality in $\lim_{s\in S}\pi_0 W_s$ detects this for all witness pairs exactly when the canonical map from $\pi_0 W_S$ is injective. Necessity follows because the two independent single-triangle equivalences realize every pair of components of $W_S$. For the earlier problems with only representatives or only class data, see Comparison §§4–5.
