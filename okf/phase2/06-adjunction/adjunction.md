---
type: research-note
title: "A2. Comparing the witnesses of an adjunction"
---

[Phase II](../index.md) · [Higher adjunction coherence (A2)](index.md) · Next → [adjunction-lifts](adjunction-lifts.md)

# A2. Comparing the witnesses of an adjunction

## 1. Statement and conventions

Use the split semantics of Phase I §§3, 7. A context $T$ is a bisimplicial set, a display a vertical Reedy fibration. Segal displays have trivial relative inner two-horn comparison with arbitrary parameters. Vertical paths are the space direction. Horizontal simplices encode arrows and composition. Work in a Grothendieck universe closed under the small products used below, including countable ones, with small contexts, displays and test objects. Equivalently, use a common inaccessible bound above all these inputs. Use the next universe for collections of all inputs. No classifier or resizing is required. We use external choice for the model and sections of trivial fibrations at generic inputs. We use strict pullbacks of displays and prescribed faces, computing derived fibers there. There is no detection principle on the objects of a directed type. The other two notes identify the additional assumptions in the row comparison and the portion valid for an arbitrary quasicategorically enriched category.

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

**Theorem.** There is an equivalence of arrows $(H\to D)\simeq(Q^+\to Q)$ over the comparison from unit and counit to the two transposes. Forgetting to $\phi$ gives $Q^+\simeq E$. In particular the comparison holds on fibers with *both* inverse homotopies specified, and on their higher path spaces. This reconstructs Riehl–Shulman 11.14 with its relative calculation. Coherent here initially means the finite half-adjoint data of Definition 11.3. The next note proves the comparison to all dimensions.

## 2. The maps through the triangles

For each composable pair use a section of the trivial display of a composite and a filling triangle. The space of such sections is contractible by lifting parameter boundaries. A triangle with prescribed diagonal $m$ is then equivalent to a path from the selected composite to $m$. Indeed the total before fixing $m$ is contractible, the projection is a fibration by boundary restriction, and one may transport from the chosen center. Use the resulting comparison also for degenerate triangles. In particular the unit paths come from degeneracies.

Use

$$
 \phi(k)=u(k)\circ\eta_a,\qquad \psi(l)=\epsilon_b\circ f(l).
$$

The reverse maps evaluate at $1_{fa},1_{ub}$ respectively. For clarity, dependent evaluation at identity over the total of arrows from $x$ is trivial for a left display there. The contraction from identity runs along the initial segment of the variable arrow, using minimum on the square. Lift from the specified center relative to that center and the given parameter boundary, then read the end. This lifts every parameter mono. The dual uses maximum and final evaluation. The representable with varying target passes the left test by splitting a lifting square into an inner triangle and one with first edge identity and diagonal prescribed. For the latter projection to the remaining edge and projection to the diagonal have the same degeneracy section, the former is trivial by Segal and the latter fibrant by boundary restriction. Thus both are trivial. Reverse for the right test. Paths between two sections inherit either test by adding the two ends of the path coordinate to the lifting boundary. This repeats with paths of paths. These arguments apply with all the other variables as parameters.

Evaluation on $F,G$ is consequently an equivalence, with the displayed inverses by the unit paths. To specify $\rho$ use right evaluation at $1_{ub}$ in the variable $l:a\to ub$. Give there the path from $u(\epsilon_b\circ 1_{fub})\circ\eta_{ub}$ to $1_{ub}$ by first removing the identity using the degeneracy and then using $\alpha_b$. For $\sigma$ use left evaluation at $1_{fa}$ in $k:fa\to b$. Give there the path from $\epsilon_{fa}\circ f(1_{ufa}\circ\eta_a)$ to $1_{fa}$ by removing the identity and using $\beta_a$. Evaluation in each case is trivial on the path family, and prefixing by a path is an equivalence. This proves $D\simeq Q$ over the specified base equivalence, as in Phase I Applications §2. The proof uses composition in the order forced by the domains. No equation of classes identifies these chosen homotopies.

## 3. Comparing the next path

Apply right evaluation once more at $1_{ub}$ to $h$, since the target of the paths is $K(-,b)$, contravariant with $a$ varying. Thus the comparison required for each $b$ is between $\sigma(\psi(1_{ub}))$ and $\mathrm{ap}_\psi(\rho(1_{ub}))$. We calculate their actual transports.

For $k:fa\to b$ let $P(a,b,k)$ consist of $m:a\to ub$, a triangle $\gamma$ on $(\eta_a,uk)$ with diagonal $m$, and a triangle $\delta$ on $(fm,\epsilon_b)$ with diagonal $k$. The map

$$
 P(a,b,k)\longrightarrow (\psi\phi(k)=k),\qquad
 (m,\gamma,\delta)\longmapsto \mathrm{ap}_{\psi}[\gamma]\cdot[\delta]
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

## 4. Forgetting coherence

For fixed $\phi$ with inverse, the space of $(\psi,\sigma)$ contracts as the fiber at identity of precomposition by $\phi$ on maps to $K$. Given those fields, the space of $(\rho,h)$ contracts as the fiber at $\sigma\psi$ of postcomposition by $\psi$ on paths. This postcomposition is an equivalence since $\psi$ is an inverse to an equivalence, hence itself an equivalence. These statements are in the binder and then on products. Conversely the two homotopies imply equivalence, since precomposition and postcomposition have homotopy inverses given by $\psi$ and the same laws. Equivalently use the two separate one-sided data of Phase I, each contractible for an equivalence. This proves the final assertion of §1. It also proves that fixing $\eta$ gives empty or contractible completions, by §2. By inversion the same is true of $\epsilon$ (inversion on equivalences is its own inverse up to the paths comparing inverses). Fixing both requires the path between them under that identification. Fixing both homotopies requires the path of §1 itself.

The constructions work over the generic parameters, using lifts from trivial displays, and restrict along arbitrary substitutions. They are maps or spans of equivalences of displays before taking sections. Inverting one uses its contractible space of inverse data with coherence, as just proved for maps of types. Thus the equivalences of arrows give equivalences on homotopy fibers, also after imposing compatible higher paths by homotopy limits. Computation by substitution is split for the chosen tables. The comparisons involving composition, inverse and transport are coherent paths. A new choice of a mere quasi-inverse with both homotopies has no such uniqueness guarantee.
