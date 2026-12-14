---
type: research-note
title: "Part IIc. Higher adjunction coherence and witness fibers (A2)"
---

[Phase II](../index.md) · [Unified paper](synthesis.md) · [Section index](index.md) · Prev ← [synthesis-part2b-kan](synthesis-part2b-kan.md) · Next → [synthesis-part3-cosmos](synthesis-part3-cosmos.md)

# Part IIc. Higher adjunction coherence and witness fibers (A2)

### A2 Adjunction. Comparing the witnesses of an adjunction

#### 1. Statement and conventions

Use the split semantics of Phase I §§3, 7. A context $T$ is a bisimplicial set, a display a vertical Reedy fibration. Segal displays have trivial relative inner two-horn comparison with arbitrary parameters. Vertical paths are the space direction. Horizontal simplices encode arrows and composition. Work in a Grothendieck universe closed under the small products used below, including countable ones, with small contexts, displays and test objects. Equivalently, use a common inaccessible bound above all these inputs. Use the next universe for collections of all inputs. No classifier or resizing is required. We use external choice for the model and sections of trivial fibrations at generic inputs. We use strict pullbacks of displays and prescribed faces, computing derived fibers there. There is no detection principle on the objects of a directed type. The next two chapters identify the additional assumptions in the row comparison and the portion valid for an arbitrary quasicategorically enriched category.

Fix Segal displays $A,B$ and maps $f:A\to B,u:B\to A$ over $T$. They may be variables. All products below are contextual, so an element over a further context gives data on **all** restrictions of its variables. Write $K(a,b)=M_B(fa,b)$ and $L(a,b)=M_A(a,ub)$ for horizontal hom displays. Put $F=\prod_{a,b}(K\to L)$ and $G=\prod_{a,b}(L\to K)$. Define the following spaces by forming the indicated displays and taking vertical spaces of sections. We also use the letters for the displays before sections.

* $E$ consists of $\phi:F$ with a proof of equivalence in the two variables. Equivalently use independent left and right inverses with their respective homotopies.
* $Q$ consists of $\phi:F,\psi:G$ and vertical homotopies $\rho:\phi\psi=1_L,\sigma:\psi\phi=1_K$. Let $Q^+$ add a path

$$
h:\sigma\psi=\mathrm{ap}_{\psi}\rho
$$

in the space of homotopies $\psi\phi\psi=\psi$. Whiskering on the right means substitution.
* $D$ consists of a unit $\eta:1_A\to uf$, a counit $\epsilon:fu\to1_B$ and triangles $\alpha,\beta$ on successive edges $(\eta u,u\epsilon)$ and $(f\eta,\epsilon f)$ with long edges $1_u,1_f$. These are simplices in function objects. We use $1$ also for the identity transformation. Let $H$ add the following three simplices in the endomorphisms of $B$. Write $d$ for the diagonal of the horizontal square obtained by composing $\epsilon$ with itself in two parameters. Its two triangles have spines $(fu\epsilon,\epsilon)$ and $(\epsilon fu,\epsilon)$. Take $\mu$ on $(f\eta u,d)$ with long edge $\epsilon$. Take tetrahedra $\omega,\tau$ with consecutive edges

$$
(f\eta u,fu\epsilon,\epsilon),\qquad (f\eta u,\epsilon fu,\epsilon).
$$

Their $012$ faces are $f\alpha,\beta u$, their $123$ faces the respective square triangles, their $013$ faces $\mu$ and their $023$ faces the degenerate triangle on $(1_{fu},\epsilon)$. The common target is $1_B$.

**Theorem.** There is an equivalence of arrows $(H\to D)\simeq(Q^+\to Q)$ over the comparison from unit and counit to the two transposes. Forgetting to $\phi$ gives $Q^+\simeq E$. In particular the comparison holds on fibers with *both* inverse homotopies specified, and on their higher path spaces. This reconstructs Riehl–Shulman 11.14 with its relative calculation. Coherent here initially means the finite half-adjoint data of Definition 11.3. The next chapter proves the comparison to all dimensions.

#### 2. The maps through the triangles

For each composable pair use a section of the trivial display of a composite and a filling triangle. The space of such sections is contractible by lifting parameter boundaries. A triangle with prescribed diagonal $m$ is then equivalent to a path from the selected composite to $m$. Indeed the total before fixing $m$ is contractible, the projection is a fibration by boundary restriction, and one may transport from the chosen center. Use the resulting comparison also for degenerate triangles. In particular the unit paths come from degeneracies.

Use

$$
\phi(k)=u(k)\circ\eta_a,\qquad \psi(l)=\epsilon_b\circ f(l).
$$

The reverse maps evaluate at $1_{fa},1_{ub}$ respectively. For clarity, dependent evaluation at identity over the total of arrows from $x$ is trivial for a left display there. The contraction from identity runs along the initial segment of the variable arrow, using minimum on the square. Lift from the specified center relative to that center and the given parameter boundary, then read the end. This lifts every parameter mono. The dual uses maximum and final evaluation. The representable with varying target passes the left test by splitting a lifting square into an inner triangle and one with first edge identity and diagonal prescribed. For the latter projection to the remaining edge and projection to the diagonal have the same degeneracy section, the former is trivial by Segal and the latter fibrant by boundary restriction. Thus both are trivial. Reverse for the right test. Paths between two sections inherit either test by adding the two ends of the path coordinate to the lifting boundary. This repeats with paths of paths. These arguments apply with all the other variables as parameters.

Evaluation on $F,G$ is consequently an equivalence, with the displayed inverses by the unit paths. To specify $\rho$ use right evaluation at $1_{ub}$ in the variable $l:a\to ub$. Give there the path from $u(\epsilon_b\circ 1_{fub})\circ\eta_{ub}$ to $1_{ub}$ by first removing the identity using the degeneracy and then using $\alpha_b$. For $\sigma$ use left evaluation at $1_{fa}$ in $k:fa\to b$. Give there the path from $\epsilon_{fa}\circ f(1_{ufa}\circ\eta_a)$ to $1_{fa}$ by removing the identity and using $\beta_a$. Evaluation in each case is trivial on the path family, and prefixing by a path is an equivalence. This proves $D\simeq Q$ over the specified base equivalence, as in Phase I Applications §2. The proof uses composition in the order forced by the domains. No equation of classes identifies these chosen homotopies.

#### 3. Comparing the next path

Apply right evaluation once more at $1_{ub}$ to $h$, since the target of the paths is $K(-,b)$, contravariant with $a$ varying. Thus the comparison required for each $b$ is between $\sigma(\psi(1_{ub}))$ and $\mathrm{ap}_\psi(\rho(1_{ub}))$. We calculate their actual transports.

For $k:fa\to b$ let $P(a,b,k)$ consist of $m:a\to ub$, a triangle $\gamma$ on $(\eta_a,uk)$ with diagonal $m$, and a triangle $\delta$ on $(fm,\epsilon_b)$ with diagonal $k$. The map

$$
P(a,b,k)\longrightarrow (\psi\phi(k)=k),\qquad (m,\gamma,\delta)\longmapsto \mathrm{ap}_{\psi}[\gamma]\cdot[\delta]
$$

uses the triangle paths of §2, in traversal order. It is an equivalence by contracting $(m,\gamma)$ to the chosen center and using the triangle comparison on the last field. This is a family equivalence. In particular $P$ has the left test over the underobject with $a$ fixed. Indeed the map of initial lift comparisons is an equivalence on both source and target by applying the contextual inverse and homotopies to sections (with the underlying arrow held fixed). The comparison for $P$ is fibrant by its display property and hence trivial.

At $(a,fa,1_{fa})$ take $p=(\eta_a,\mathrm{deg},\beta_a)$, where the degeneracy repeats the target. This gives the center value of $\sigma$. At $(ub,b,\epsilon_b)$ take $q=(1_{ub},\alpha_b,\mathrm{deg})$, repeating the source of $\epsilon_b$. This gives $\mathrm{ap}_{\psi}[\alpha_b]$ followed by the right unit path $r:\psi(1_{ub})=\epsilon_b$. To check the change of endpoint, set $s=\psi(1_{ub})$. Transport in $(\psi\phi(k)=k)$ along $r:s=\epsilon_b$ sends a path $z$ to

$$
(\mathrm{ap}_{\psi\phi}r)^{-1}\cdot z\cdot r .
$$

This follows by path induction. With $z=\mathrm{ap}_{\psi}(\rho(1_{ub}))$ the first factor cancels the image of the prefix used in §2, yielding exactly the path for $q$. The other side transports to $\sigma(\epsilon_b)$ by dependent application. This cancellation is essential even for identity functors.

Thus $h$ amounts to comparing transport of $p$ at $a=ub$ along the canonical arrow from identity to $\epsilon_b$ in the underobject with $q$. Evaluation and its lifting proof identify this transported value with the value of the extended section. The desired path space equals the space of dependent arrows over this canonical arrow from $p$ to $q$. Indeed lifts with just the start form a contractible space, and endpoint projection is fibrant, so its fiber computes the path from the endpoint of the chosen lift to $q$.

Here are the full boundaries of that last calculation. Write $012$ below and $0'1'2'$ above for a triangle times an interval. The $\gamma$ prism has bottom the target degeneracy of $\eta_{ub}$ and top $\alpha_b$. Side $01$ is constant in time, side $12$ is the image under $u$ of the minimum square on $\epsilon_b$, and side $02$ is free. Fillers including this free side form a contractible display by the inner two-horn test with the time ends added to the parameter boundary. Use $\alpha_b$ on the monotone map of the prism to the ordinal two which sends the lower vertices to $0,1,1$ and upper vertices to $0,1,2$. This has the given sides. Restricting to this choice preserves the total homotopy type since the remaining prism projects fibrantly over these choices.

The $\delta$ prism has bottom $\beta_{ub}$, top the source degeneracy of $\epsilon_b$, side $01$ the $f$-image of the previously free side, side $12$ the square for $\epsilon$ at $\epsilon_b$, side $02$ the minimum square. The three tetrahedra in order are

$$
(0,0',1',2'),\quad (0,1,1',2'),\quad (0,1,2,2').
$$

The first has all faces except the one omitting $0'$ prescribed. Its filler space including that face is contractible by the inner horn test, and we use the double degeneracy with first three vertices equal. The second now has faces $f\alpha_b$, the first square triangle, the new face shared with the third, and the prescribed source degeneracy. The third has $\beta_{ub}$, the second square triangle, that same shared face and the source degeneracy. In local order these are precisely the $012,123,013,023$ faces in §1. Thus the remaining choices are $(\mu_b,\omega_b,\tau_b)$. The inner three-horn test used here follows from the relative two-horn test by the product generation of inner horns in Riehl–Shulman A.21–23, applied with arbitrary extra parameter boundaries. All prism restrictions are along monomorphisms. Taking products in $b$ assembles exactly the simplices of the function object. This gives the equivalence over $D$, including the two maps whose equality is being compared.

#### 4. Forgetting coherence

For fixed $\phi$ with inverse, the space of $(\psi,\sigma)$ contracts as the fiber at identity of precomposition by $\phi$ on maps to $K$. Given those fields, the space of $(\rho,h)$ contracts as the fiber at $\sigma\psi$ of postcomposition by $\psi$ on paths. This postcomposition is an equivalence since $\psi$ is an inverse to an equivalence, hence itself an equivalence. These statements are in the binder and then on products. Conversely the two homotopies imply equivalence, since precomposition and postcomposition have homotopy inverses given by $\psi$ and the same laws. Equivalently use the two separate one-sided data of Phase I, each contractible for an equivalence. This proves the final assertion of §1. It also proves that fixing $\eta$ gives empty or contractible completions, by §2. By inversion the same is true of $\epsilon$ (inversion on equivalences is its own inverse up to the paths comparing inverses). Fixing both requires the path between them under that identification. Fixing both homotopies requires the path of §1 itself.

The constructions work over the generic parameters, using lifts from trivial displays, and restrict along arbitrary substitutions. They are maps or spans of equivalences of displays before taking sections. Inverting one uses its contractible space of inverse data with coherence, as just proved for maps of types. Thus the equivalences of arrows give equivalences on homotopy fibers, also after imposing compatible higher paths by homotopy limits. Computation by substitution is split for the chosen tables. The comparisons involving composition, inverse and transport are coherent paths. A new choice of a mere quasi-inverse with both homotopies has no such uniqueness guarantee.

### A2 Lifts. Coherent extensions and their fibers

#### 1. The categorical construction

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
\eta=u\epsilon f\cdot\eta_0uf\cdot\eta =u\epsilon f\cdot uf\eta\cdot\eta_0=\eta_0
$$

with composition here read right to left.

The subcomputads generated successively by $\epsilon$, $\beta$, $(\omega,\tau)$ and all of $\mathrm{Adj}$ are parental. This means every nonfillable atomic generator has its designated fillable parent present, as in 4.2.1–5. In particular $\alpha$ has parent $\omega$ and $\mu$ has parent $\tau$. For nested such stages containing $f,u,\epsilon$, with the latter an adjunction counit, Proposition 4.4.7 gives contractible Kan fibers. Its relative mechanism matters here. The filtration of 4.2.15 adds inner horn fillers or the outer lift at the universal counit with its missing generator. The latter is the relative terminal-object lifting problem in 4.3.6. Theorem 4.3.8 solves these against local isofibrations. In a fiber, extend a parameter from a simplicial subset to a larger set by applying that theorem to restriction of enriched powers, a local isofibration by cartesian closure of the Joyal model structure. The fixed smaller diagram becomes constant in the new parameter, hence still has an adjunction counit. This gives the boundary lifting property, explaining the strength of the fiber assertion. For the moving stages fibrancy and contractible fibers now give trivial fibrations. Reverse the hom-quasicategories and exchange the two adjoints for the other assertions. The walking adjunction is carried to itself with this relabeling by its free 2-category property, and the reversed $\beta$ becomes $\alpha$. Reversing simplex orders reverses the icon parameters too, preserving spaces up to the corresponding opposite. Finally the case of just $f$ is Theorem 4.4.18, where $u$ is allowed to move. This proves the theorem.

#### 2. Which data can be prescribed?

All fibers below are homotopy fibers. For the computad restrictions the strict models just proved give the same answers. Write $C(c,c')$ for the path space in $C$. We obtain the following graph description.

$$
(Z\to U\times C)\simeq (\mathrm{graph}(t):U\to U\times C), \qquad t:U\simeq C.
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

#### 3. Higher prescriptions and relative images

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

#### 4. Parameters and transport

All restriction maps above are natural for enriched functors. If equivalences $s:f\to f'$ and $v:u\to u'$ vary the functors in the cores, transport sends the unit to $(v*s)\eta$ and the counit to $\epsilon(s*v)^{-1}$, where $*$ is horizontal composition in written functor order and the displayed formulas include coherent choices of composites. Indeed an edge of the icon projects to squares on the unit and counit with exactly these sides, and the other side identity. Lift it from a chosen full diagram by restriction to the 0-generators on cores. The space of such lifts with initial value fixed is contractible by the endpoint inclusion. Higher simplices give the same transport with all composition coherences by horn lifting. Prescribing the end as well is a boundary problem of §3. This proves transport of the actual unit and counit, including the square data, without asking a general noninvertible change of functors to transport an adjunction.

For a coherent diagram of tests and restriction functors use the homotopy limit of these space diagrams. All graph formulas are spans of natural projections, hence survive such limits, as do the fiber formulas for compatible specified data. Explicitly, take the limit of the pointwise pullback defining the fiber and interchange limits by their mapping property. A pointwise equivalence is invertible as a natural transformation, so a coherent input with objectwise contractible completion spaces has contractible coherent completions. With two prescribed witnesses one needs a path of the two **sections** in the corresponding family of spaces. Having only their components separately at each test loses the transition data. In a directed parameter one may instead require an adjunction in a particular category of diagrams over that parameter. Apply the theorem in its enriched mapping objects when locally quasicategorical. This uses the transformations over the whole diagram. It does not follow from a list of objectwise classes. The next chapter realizes these distinctions with concrete substitutions.

More explicitly, for a small indexing category $S$ of coherent tests (possibly an infinity-category), fix coherent representatives and both witnesses. Write $W_s$ for the spaces of §2 in the graph coordinates, using the natural span to obtain these coordinates coherently. The two witnesses give points $w_a,w_b$ of $W_S=\lim_{s\in S} W_s$. Then

$$
\lim_{s\in S}\mathrm{Path}_{W_s}(w_{a,s},w_{b,s})\simeq\mathrm{Path}_{W_S}(w_a,w_b).
$$

Indeed the endpoint pullback commutes with the limit, as does taking maps out of the interval. Existence is thus equality in $\pi_0 W_S$. Equality in $\lim_{s\in S}\pi_0 W_s$ detects this for all witness pairs exactly when the canonical map from $\pi_0 W_S$ is injective. Necessity follows because the two independent single-triangle equivalences realize every pair of components of $W_S$. For the earlier problems with only representatives or only class data, see Comparison §§4–5.

### A2 Comparison. Comparing section spaces, icons and row witnesses

#### 1. Relative Segal inputs

In the model of Adjunction §1 form a category enriched in simplicial spaces on the two labels $A,B$. Write $V(X,Y)$ for the external enriched hom of maps over $T$. In bidegree $(m,n)$ use maps from $X$ times a horizontal $m$-simplex and vertical $n$-simplex to $Y$ over $T$. Composition uses the diagonal. Each hom is a Reedy fibrant Segal space. Indeed matching lifts transpose to display lifts after multiplying the parameter by $X$, and the inner two-horn test follows by using $X$ with the parameter in the relative test. Apply Riehl–Shulman A.21. Thus its row $RV$ at vertical degree zero is a quasicategory by Joyal–Tierney 3.9. These are functors and transformations **in context**. The model uses the external choice and strict boundary pullbacks of Adjunction §1. The columnwise tests do not use detection on objects of a directed type. For a further context the same construction and pullback give enriched restriction functors.

For a subcomputad $S$ on the two objects form a simplicial space $V_S$ of diagrams, by allowing a common bidegree of parameters in all the homs. Each new atomic $k$-simplex pulls back

$$
V(X,Y)^{\Delta^k}\longrightarrow V(X,Y)^{\partial\Delta^k}
$$

in horizontal powers. It is a fibration in the Segal space model by Rezk 7.1. Restrictions are towers of these fibrations. The initial choices of the 0-generators can also be fixed throughout by pulling back at a point. The zeroth horizontal column of $V_S$ is the vertical space of section data, and $R V_S$ is the corresponding icon object for $RV$. This follows from evaluation and the free simplicial computad construction, since taking rows preserves limits and horizontal powers. It includes the actual maps of diagrams for forgetting fields.

**Lemma.** With the 0-generators fixed, $V_S$ is homotopically constant in horizontal degree, even for noncomplete Segal inputs.

**Proof.** For a Segal space $V$, first consider $V^{\Delta^1}$ with both vertices fixed throughout the parameter. Its degree-one column projects trivially onto degree zero by evaluation at the initial time. In the square the two endpoint edges in time are identities. Supply the diagonal and first triangle by inner composition of the initial arrow with the target identity. Supply the other triangle by the trivial projection with first edge identity and given diagonal proved in Adjunction §2. This works with arbitrary vertical boundaries. Segal restriction for this fixed-endpoint object (a pullback of a Segal fibration) now shows that every column is equivalent to column zero, since a string of squares is obtained by iterating that trivial projection.

For a simplex with just its vertices fixed, restrict to its spine. This is a trivial fibration of Segal spaces since spine inclusion is a Segal equivalence by the defining test, and powers satisfy the cartesian axiom. With vertices fixed the spine gives a product of the objects just treated. For a general shape with fixed vertices attach simplices by dimension. Boundaries with vertices fixed are covered by the lower-dimensional assertion. Each pullback computes a homotopy pullback columnwise by Reedy fibrancy of restriction. Towers also compute homotopy limits columnwise. Homotopical constancy survives these limits by comparison with the constant diagram on column zero. This proves the assertion for any shape, and then for the tower for $S$, since every boundary vertex is a fixed composite. In particular we have used no identification of equivalent objects with paths of objects in $A$ or $B$. 

For any such horizontally homotopically constant Reedy fibrant $X$, the two maps by degeneracy

$$
X_{0,*}\longrightarrow \mathrm{diag}(X)\leftarrow RX
$$

are weak homotopy equivalences. The left is a columnwise equivalence before diagonal. The right is a rowwise weak equivalence by Joyal–Tierney 3.9 and 1.15, since $X$ is Segal. Recall the diagonal lemma here follows by realizing in both directions. On products of representables double realization agrees with diagonal realization by the prism subdivision of a product, hence on colimits. Degreewise equivalences realize to equivalences by skeletal attachment along degeneracy subcomplexes (latching unions use the lower-degree intersections of degeneracies) and then passage to the union. The row is Kan since lifting any horn against $X$ in horizontal degree is possible. Indeed restriction to a horn on columns is a fibration by Reedy fibrancy and an equivalence, by comparing the face union to a constant space over its contractible face diagram. More explicitly, glue the faces containing the distinguished vertex successively along their intersections, which are again unions of faces containing that vertex, starting with a single face. Restriction to that vertex is an equivalence at each step. This proves the lemma and the natural comparison.

Consequently the **same diagram of spaces**, including all restrictions and common faces, compares the vertical calculation to Lifts §§1–3 in $RV$. The zigzag is identity on vertices and respects composition induced by enriched functors. In particular the vertical space of full structures maps by a trivial Kan fibration to $H$. It is a fibration by the cell construction. It is an equivalence by the lemma and the parental theorem. This proves

$$
Z_{\mathrm{vert}}\longrightarrow H\simeq Q^+\longrightarrow E
$$

is an equivalence compatible with $D\simeq Q$ before forgetting to $E$. The comparison from the full structure to the transpose is its unit acting on arrows. Its inverse over a given equivalence uses evaluation at identity, coherent inverse data, the prism comparison and parental completion. These are inverse up to coherent homotopy by the proved equivalences.

This also works before closing the context. Form the display of all simplices by the same cell tower using relative function objects. Relative powers and boundary restrictions are displays by Phase I §3, and towers of fibrations are fibrations. Over any test context with a specified $H$, the space of sections of its full completion is contractible by the preceding proof there, using the fiber of a trivial fibration. Hence the completion projection is trivial as a display. For a mono of test contexts the restriction on those section spaces is a Kan fibration by the vertical display test with that mono and vertical horns. It is an equivalence since both spaces contract, hence it lifts vertices. This supplies exactly the required extension against the mono. This argument allows a generic solution and every substitution of it, including substitution through parameters that are directed. No check at just the vertices of $T$ would give that conclusion.

#### 2. Complete homs and the concrete row

For a complete Segal space $X$ one has the product-natural comparison

$$
X_{0,*}\longrightarrow \mathrm{diag}(J_h X)\leftarrow J_0(RX).
$$

Here $J_h$ takes the core in each horizontal row. The right arrow is a rowwise equivalence before diagonal by Joyal–Tierney 3.9 and 1.16. For the left, the column of equivalence edges consists exactly of the components of $X_{1,*}$ representing invertible arrows. Indeed the rows compare categorically by degeneracy and vertex restriction, so invertibility is tested at any vertical vertex, and the row homotopy category agrees on arrows with that of the Segal space. For the latter assertion, paths with fixed endpoints give equality by lifting the degenerate triangle along the path. Conversely a triangle with one identity side compares the two parallel edges by a vertical path since the space of composites and their fillers for the spine is contractible. Inner composition gives the same composition of classes. Equivalence is invariant on components even for moving endpoints by the Segal equivalence-edge criterion (Rezk §5). Thus degree one compares to degree zero by completeness. Higher degrees restrict trivially to strings of equivalence edges by Segal restriction pulled back to those components. Each endpoint on the equivalence edges is a trivial fibration by completeness and Reedy fibrancy. Hence the strings compare to degree zero too. The diagonal lemma proves the claim. All arrows are identity on vertices. This construction compares vertical paths to invertible row transformations with **their full path spaces**, also relative to endpoints. It preserves products and the evaluation of any enriched composition because taking cores preserves products and the two degeneracies are natural. It does not turn an arbitrary directed transformation into an equality.

For complete $A,B$ over a point, $V_S$ allowing the functors to vary is complete by the same tower in the complete model using Rezk 7.2. Thus the comparison to cores holds also with varying functors. It agrees with §1 for fixed functors, where the rows are already Kan (also at every vertical degree by the horn tests). One may take only the relevant components, for example counits of adjunctions. In particular a fixed left adjoint with variable right adjoint has contractible completion when eligible, now in vertical data as well. For arbitrary Segal inputs §1 only claims the fixed-functor comparison. The indiscrete groupoid on two distinct objects regarded as a vertically discrete nerve illustrates the issue. For a functor from that groupoid to the point each object supplies a left adjoint with its unique unit and counit, while the two choices have no vertical path.

Here is the second comparison needed in Phase I. For CSS fibrations $X,Y$ over a complete $S_0$ let $V(X,Y)$ now mean maps over $S_0$. This hom is complete by the cartesian axiom on taking the fiber of $Y^X\to S_0^X$. The simplicial functor on rows

$$
R V(X,Y)\longrightarrow \mathrm{Fun}_{RS_0}(RX,RY)
$$

is locally a trivial fibration. To recall the proof, let $d$ denote vertical constant inclusion of a simplicial set. The map $d RX\to X$ is monic by retraction in each degree and a CSS equivalence by the derived counit of Joyal–Tierney 4.11, since $X$ is complete and every simplicial set is cofibrant. A boundary lifting problem for row evaluation prescribes a map over $S_0$ out of

$$
(d\partial\Delta^n\times X)\cup(d\Delta^n\times d RX)
$$

into $Y$. Its inclusion into $d\Delta^n\times X$ is a trivial CSS cofibration by the cartesian axiom. Lift along $Y\to S_0$. This proves the claim for this actual evaluation, with identities and composition preserved. Applied to $A,B$ over a point it gives the Lifts §3 relative comparison on every subcomputad, including prescribed row simplices strictly matched on the specified generators. A vertical path is compared through the core zigzag, so an identification with its row image is understood in spaces. There is no strict identification of the two interval directions.

The same reasoning works for CSS fibrations over a complete directed base as an assertion about **external enriched slice maps**. For the internal prism theorem use the relative Segal display condition of §1. A CSS fibration over a complete base satisfies it since the horizontal two-horn inclusion is a Segal equivalence and the cartesian model supplies its relative power test. The calculation is about triangles and transformations over the base. It does not replace them by separately chosen fiber transformations.

#### 3. The inverse isomorphisms in the comma comparison

Take the complete situation over a point and $S_0=A\times B$. Let $K,L$ now denote the two arrow totals of Adjunction §1. Endpoint evaluation is a CSS fibration by the cartesian axiom, so $K,L$ are CSS fibrations by pullback. Their rows are the fixed arrow models for the two commas. The products $F,G$ of Adjunction §1 have vertical section spaces exactly $V(K,L)_{0,*},V(L,K)_{0,*}$. In the row slice use the cores of the two functor objects in §2, and similarly for both endomorphism objects. Define $Q_r$ using maps in the two directions and paths of their composites to identities in these cores, $Q_r^+$ by adding the same higher path as in Adjunction §1 and $E_r$ by retaining the forward equivalence. In particular actual row isomorphism edges over the base are admissible paths. If the given edge points from identity to a composite, reverse it in the core, retaining the inverse comparison. Inverse edges with a chosen one-sided inverse triangle for an equivalence form a contractible space by the outer horn test with that edge fixed, or by the Kan horn test in the core.

The core zigzag of §2, followed by row evaluation, gives equivalences of these spaces from $Q,Q^+,E$. Indeed it is a product-preserving zigzag of equivalences on the four mapping spaces respecting identities and composition. The displayed path conditions are homotopy pullbacks of endpoint maps, and the coherence uses maps between those very path objects induced by composition. If a middle diagonal requires fibrant replacement one may use singular complexes of realizations, preserving finite products in compactly generated spaces. Thus all three comparisons commute with forgetting fields. Equivalence in the slice of displays here means a vertical inverse with the two laws over the base, equivalent to the internal proof by Adjunction §4, since these are exactly maps and homotopies over $A\times B$. Equivalence on the row side is equivalence in the enriched slice, precisely the inverse-isomorphism sense of Riehl–Verity 3.4.13.

In particular for **fixed actual maps** in both directions on rows one may first lift the maps strictly by the local trivial fibrations. Then lift both specified paths of composites via the equivalences of fixed-endpoint path spaces. With the identifications of their images included this gives contractible lift spaces, also for a prescribed comparison between paths with matching boundary. The same statement for moving maps follows by the total comparison. To demand coherent structure over those two paths is a different fiber. It is the space of paths between $\sigma\psi$ and $\mathrm{ap}_\psi\rho$ in the row calculation. It can be empty. Forgetting the paths while retaining just the forward equivalence gives a contractible space of coherent structures with its specified identification, and similarly for just the inverse equivalence. At an identity, the chosen forward and reverse maps give the unit and counit by evaluation, with the unit comparisons in Adjunction §2. This identifies the images also on the row, since evaluation at the two identity insertions is composition and restriction of the underlying maps, and the section formulas commute with row restriction.

In the other direction a full row adjunction lifts through §2 and §1 with specified comparisons, and its two transposes in the row commas send an arrow to the unit or counit paste of Adjunction §2. In particular the pastes agree as classes with the defining pastes in Riehl–Verity 4.4.2. This supplies representatives for the fibered equivalence. We assert no equality with arbitrary choices of induction fillers in that proposition. From an adjunction of classes one first supplies representatives and one triangle, as in Lifts §2. This both recovers the existence statement of Phase I Relative §4 and distinguishes it from lifting arbitrary prescribed inverse laws coherently.

#### 4. Sharpness and applications

For an explicit family of examples let $X$ be a small Kan simplicial abelian group with nonzero $\pi_n X$, where $n=2,3$ or $4$. For instance take degree $j$ the normalized integral $n$-cocycles on the ordinal $j$ simplex, with pullback along ordinal maps. To see these claims directly, maps from any simplicial set correspond to normalized cocycles by evaluation on its simplices. On a horn a cocycle extends by first extending the cochain by zero and then correcting its coboundary in the relative cochain complex, acyclic since it has just the missing face and the simplex joined by differential a signed identity. This proves Kan. The cocycle with value one on the top simplex of the $n$-simplex and zero boundary gives a nonzero spherical class. Its value cannot change under a homotopy rel boundary, by summing the cocycle equation over the oriented prism (interior facets cancel and side facets have zero value).

In the quasicategory cosmos take $f=u=1_X$. Equivalently use the complete presentation with horizontal degree $j$ the core of $X^{\Delta^j}$ by Joyal–Tierney 4.9–11. Every endotransformation of identity is a path from identity to itself in the Kan complex $X^X$, hence an eligible unit or counit by taking its inverse. Thus

$$
C=\Omega(X^X,1_X),\qquad X\longrightarrow X^X,\quad z\longmapsto (x\mapsto x+z)
$$

with evaluation at zero retracting the second map. Fix the two identity transformations and the degenerate coherent diagram. The space $W$ based there is equivalent to $\Omega^2(X^X,1_X)$. For $n=2$ retain the degenerate $\beta$ and take an $\alpha$ corresponding to the component obtained by translating the nonzero sphere. The equivalence to $T_\alpha$ is realized by restricting lifts, so this is an actual available triangle, yet the two components disagree. There is no coherent extension. For $n=3$ take both degenerate triangles. The lift space has more than one component by $\pi_3 X$. For $n=4$ it has a nonzero fundamental group by $\pi_4 X$, so even homotopies between compatible higher choices can carry information. The retract proves nonvanishing in each case. With $n=2$ one can also vary the counit around the resulting nontrivial loop of $C$, keeping the unit constant over the circle. Each pair of representatives separately extends because the loop stays in one component. A coherent family would give a homotopy to the constant loop by Lifts §2, impossible since a freely nullhomotopic loop represents the trivial group element. These examples are within the complete comparison and so test actual limits on the synthetic lifting assertion.

For a directed application let $I$ be any small nonempty ordinary category, $i$ a terminal object, and $Y$ any small quasicategory. The unique maps to $i$ give a transformation $1_I\to\mathrm{const}_i$ restricting at $i$ to identity. Precomposition yields a unit $D\to\Delta D(i)$ for diagrams $D$ of shape the nerve of $I$ in $Y$, where $\Delta$ is the constant diagram functor. Evaluation at $i$ is left adjoint to $\Delta$ with identity counit. Indeed restricting the unit to $i$ or to constant diagrams gives precisely identity, so both triangle equations hold with degenerate witnesses. All this is uniform in $D$ and in functors on $Y$. More strongly the ordinary adjunction of the projection to a point with right adjoint $i$ gives a strict 2-functor out of the walking adjunction. Taking nerves and precomposing into $Y$ reverses the functors and preserves the transformation direction. This gives the full coherent diagram (relabel by the walking property for reversal of 1-cells). On simplices the operation is precomposition with the varying functor using the same parameter, hence respects enriched composition. This chooses compatible degeneracies and higher witnesses. Use the complete presentations of the two quasicategories and their induced functors, whose rows are precisely the given ones. Sections 1–3 now yield the equivalence

$$
M_Y(D(i),y)\simeq M_{\mathrm{Fun}(I,Y)}(D,\Delta y)
$$

in the corresponding presentations, with forward map composing the constant image with the stated unit, inverse evaluation at $i$, both homotopies and the higher comparison matching the prescribed diagram. Here $I$ inside a functor object means its nerve. This derives the hypotheses without postulating a transposition. Taking $I$ the arrow category with two objects and $Y$ the preceding space times the nerve of the walking arrow gives direction and nontrivial higher paths together.

Finally the Phase I pointwise adjoint argument produces a unit whose transpose is an equivalence in both variables. It therefore has contractible coherent completion over that actual unit. If a section is obtained by lifting an invertible unit, transport its comparison by Lifts §4 before using it at the new section. The chosen strict section and its base equality still come from the original fibration argument. For an all-diagram pointwise right extension, restriction is left adjoint and the assembled comparison has the specified counit. Fixing this counit alone gives contractible completion, hence the mate calculations can use that very counit with higher coherence. Powers preserve the diagram by pointwise enriched composition, and precomposition into a fixed target uses reversal of 1-cells as above. For a partial eligible domain the universal property still controls its representing counit. An adjunction of unrestricted diagram categories requires eligibility everywhere. No new preservation of limits or arbitrary base change follows from coherent completion.

#### 5. What a family of classes supplies

Let $S$ be any indexing infinity-category within the common bound, and consider a coherent diagram of the fixed-functor problems in Lifts §4. A compatible class of adjunctions gives a diagram of **components** of $U$ (for a class specified coherently in the discrete sets of components, pull back along that section). Its limit is the space of coherent solutions by the graph comparison. There is no general reason for such a limit of connected spaces to be inhabited. Here is a realization, in addition to the representative obstruction of §4.

Use the same simplicial abelian group $X$ with $n=2$, and let $S$ be its underlying space. In the space of functors $X\to X$ take $f$ constant at identity as a family and $u$ the translation family of §4, indexed by $S$. Every translation is an equivalence and is connected to identity since $X$ is connected. At every point there is an adjunction of the pair. One can choose its class compatibly. The family of class sets over $S$ is a local system by transport in Lifts §4. Every loop of $S$ contracts since $X$ has only degenerate edges, so all monodromy of sets is trivial. Choose the identity class at zero. Transport gives a well-defined compatible class section, independently of paths, since transport of sets factors through the fundamental groupoid. A coherent realization would give in particular a path in the functor space from the constant identity family to the family $u$ (the unit, with $f=1$). Evaluation at zero would contract the identity map of $X$ to zero, contradicting the nonzero $\pi_2$. Thus even compatible choices after taking classes can fail to lift in a family. The argument needs just one transported class, without any uniqueness claim for classes in an individual fiber.

In contrast, for a coherent unit section whose individual values are eligible, the extension spaces in the problem indexed by $S$ contract by Lifts §4. For a family of equivalences of functors these are exactly the transported units, since the squares specifying transport are part of the section. These statements concern homotopy coherent variation. The generic split comparisons of §1 restrict on the nose on tables. One can realize the space-indexed example in the complete model by the core powers on $X$ with a vertical parameter $S$. In degree $m$ they are $X^{\Delta^m}$ since $X$ is Kan. Addition of a constant simplex in the horizontal variable defines the varying map $u$ strictly. A unit on that family at input zero would be a map $S\to X^{\Delta^1}$ with ends zero and identity, the same impossible contraction.
