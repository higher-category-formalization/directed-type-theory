---
type: research-note
title: "A right-extension leg through the common verifier"
---

[C1 algorithms](../index.md) · [Integrated Theorem S, execution order and worked example](index.md) · Next → [synthesis-evidence](synthesis-evidence.md)

# A right-extension leg through the common verifier

## 1. Input graph

Use the example of extraction-application §§1–4, with additional comparison and safety requests. This specifies a paper run of Theorem S. All labels below abbreviate the entire displayed formations at the indicated scopes. Use a directed root with true guard and no free coordinates. The D signature has three nullary symbols $A,B,C$, each with the empty arity proof. Every display here has level zero in D. The C1 frame is $c_A,c_B,c_C:U_0$ with each symbol read by decoding its variable.

Take $X$ with ordinary declarations in this order.

$$
u:A\to B,\quad l:B\to A,\quad F:A\to C,\quad H:\Pi_{x:A}\mathrm{Hom}_A(l(u(x)),x),\quad a:A,\quad z:D,\quad r:C,\quad \tau:C\to M(z),\quad t:D .
$$

Here $\mathrm{Hom}_A(x,x')$ is a plain interval section in $A$ with ordered prescriptions $0\mapsto x,1\mapsto x'$. The moving interval $M(z)$ in $D$ has identity observer and just $0\mapsto z$. All tuple domains are true. Each endpoint test is the conjunction of the two inequalities. In the arities of $H$ and $\tau$ use the preceding declarations by lookup and product application. The observer of $M$ is lookup in the domain extended by $D$. The two Hom restrictions have typed endpoints on their false intersection and hence an overlap proof. This forms the telescope by the product and section rows. Extend $X$ to $W$ by $y:A,p:I_A(a,y)$ using lookup and path formation. Supply the point $a$ and specify this pair for specialization. Add only $c:U_0$ on the source side.

Let $K_f$ be a fixed patchless interval in $D$ with identity observer. Put $E(y)$ moving with body $C\times D$ and observer second projection, with positions

$$
i=0\mapsto(F(l(u(a))),z),\qquad i=1\mapsto(F(y),z).
$$

Write $B_*(y)=E(y)\times K_f$, using nondependent sums throughout for crosses. Each prescription is typed by lookup, application and pairing. Restrict these typings to the intersection and use falsity for the overlap. In the observer scope use projection from the variable of the formed sum. This gives the two section formations and hence their sum. Each ordinary declaration is negative, since $A,B,C,D$ have both signs, and the products use positive domains and negative bodies. The specialized result is positive by the sum and section clauses. The extra parse is the universe leaf.

In source expressions suppress frame notation. Use the branch syntax

$$
s_1=\mathrm{abs}_{E(a)}(i.(F(H(a)@i),z)),\qquad s_2=\mathrm{abs}_{K_f}(j.t),\qquad s=(s_1,s_2).
$$

Here @ denotes evaluation with the full Hom label. Set $r'=(\lambda b:U_0.r)(c)$. Decorate the first abstraction with the moving instruction $(M(z),\tau(r'),0)$ at the domain, the second with the base instruction $t$. In the following construction apply weakening to those instructions at every occurrence, including under a branch binder. There are no further marked introductions in the written operands.

Set $V=\mathrm{El}_0(c)$, $N=V\to V$, $L(y)=\Pi_{n:N}B_*(y)$, $d(y)=\mathrm{quote}_0(L(y))$. Form the path action and the source term by

$$
v=J(A,a,(x,e).I_{U_0}(d(a),d(x)),\mathrm{refl}(d(a)),y,p),
$$

$$
h=J(U_0,d(a),(b,e).\mathrm{El}_0(b),\lambda n:N.s,d(y),v)(\lambda x:V.x).
$$

For $v$ the prefix contains $a,c$ and the motive under fresh $x,e$ uses just $x$ of the two new entries. This can be formed directly in the full source scope by weakening earlier data, avoiding any exchange of dependent pair members. The outer application label is $L(y)$. Supply the Written request for $h:B_*(y)$ and request based extraction. The graph also asks for a generic comparison of the weakened sharpened output with $h$, the constant specialization of that comparison's endpoints, and the strict checks below.

## 2. K and explicit input equations

At every At call use the certified comparison of §3 of Theorem S. K first forms the frame, parameter and extra declarations. Each two-position formation compares the typed restrictions on the dead intersection, preserving both positions. For the first abstraction the two agreement comparisons take the following typed common values at the body type.

| Guard | Reading of the restriction of the body and prescription |
| --- | --- |
| $i=0$ | $(F(l(u(a))),z)$ |
| $i=1$ | $(F(a),z)$ |

Indeed at the generic $i$ the section $H(a)$ is neutral and neither endpoint is forced, as seen on the opposite singleton for each test. At the two restrictions the forced lists are respectively the first and the second singleton position. Re-entering evaluation cuts the corresponding prescription, and evaluation inside the application and pair supplies the displayed readings. They are exactly the required equations after assembly. In particular substituting in a saved neutral tree and keeping its head would fail.

In the moving instruction K forms $U_0$ at one and $C$ at zero, then the product from $U_0$ to $C$ at one. The body $r$ and argument $c$ type by lookup. Application gives $r':C$ and $\tau(r'):M(z)$. K constructs the moving generator at the admitted tuple zero, retaining the section proof. The two ends of the safety transfer comparison are

$$
g'=\tau(r')@0,\qquad o=\mathrm{snd}(F(H(a)@i),z).
$$

Both are typed at $D$ throughout the domain. The left reading uses the sole forced patch of $M$, and the right uses the projection computation. Both give $z$. Compose the first reading with the inverse second and transfer the generator. The fixed comparison has ends $t$ and the weakening of $t$ after insertion in the identity observer. Reflexivity works throughout its domain. The base link goes to the scope before $j$. The two introductions and pairing now type $s$.

For the action $v$, K constructs the path display over $U_0$ at one. The branch is reflexivity at the instantiated point. For the outer lifting the motive forms at zero under the code and path. At compares $L(a)$ to $\mathrm{El}_0(d(a))$ for the lambda branch, then compares $\mathrm{El}_0(d(y))$ to $L(y)$ for the final application. Both pairs normalize to the indicated product by decoding quotations. The checked identity argument is at $N$, so the result is $B_*(y)$. No equation of codes is inferred from those decodings.

Here is a second set of requests at $X$ with the same frame and extra $c$. It exercises the Given port and distinguishes equality reflection from extraction of a safety judgment. Form $g=\tau(r)@0$ directly in D by application and admitted evaluation. Import the explicit C1 proof

$$
e_g:\hat g\equiv z:D .
$$

Its endpoints use the sharpened application, domain and evaluation proofs and the lookup of $z$. Its last row is the arbitrary-section boundary rule at position one. Ask for standalone reflection at the D endpoints $g,z$. On the same store build the following additional source premises by direct rows.

1. Type $r'$ as above, and use the matched application computation to $r$. Apply congruence of $\tau$ application and of evaluation at zero. This gives $g'\equiv\hat g$. Compose with the imported $e_g$ to obtain $g'\equiv z$.
2. Use moving elimination on $\tau(r')$ at zero to prove safety of $g'$. Ask for strict extraction of the two coordinates $g',z$ at the constant display $D$, their supplied equation and safety of the first.

All links are to previous proofs. The first imported equation is an input to the transitive proof even though a fresh comparison could also prove its conclusion. The verifier checks this boundary step on its written typings and index before using the transitive proof. Neither the reflected equation nor the requested D safety is needed to verify the input.

## 3. Strict run and return through the pair

Specialization uses $i_0=(1_X,a,\rho_a)$ and $i_0^+$ retaining $c$. On $h[i_0^+]$ the inner lifting on reflexivity returns $\mathrm{refl}(d(a))$. The outer lifting then returns the lambda at the matching code. Application returns $s$ since the branch binder $n$ is unused. These steps give the equality to $s$ with the two decoding conversions above. The source tree thus keeps the pair of introductions and the unforced generic evaluation of $H(a)$. The instruction and $r'$ were always outside the computational syntax. Their typed proofs remain available.

For the interpreter take the three frame programs, the Up families on the nine ordinary variables and the trivial token for $c$. T takes the outer lifting's branch directly. Its path premise $v$ has already been checked and interpreted semantically, so T makes no call on the inner lifting here. Application enters the lambda with an argument family and returns the pair of introduction tokens. On the first section Down calls the body program at the generic tuple. Reflection of $H$ demands the image of $a$ and returns its plain section with evaluation procedure. The evaluation gives the D typing of $H(a)@i$. Reflection of $F$ reads this argument and gives the D application. Pair with the image of $z$. DEq checks the same two agreements as in §2 by the D boundary laws.

The safety procedure follows the input transfer to the moving rule. Reflection of $\tau$ requests a D coordinate for $r'$. Its family enters the lambda and obtains the image of $r$ by lookup, with no need to decode $c$. Thus the D proof has the moving rule on $\tau(r)$ and $0$. DEq compares $g$ to the observed projection by way of $z$ and supplies the transfer. Down on the second section receives $t$ at the base. DEq verifies descent against its weakening. This gives a D proof of exactly the two abstractions in §1 with these choices, and pairing gives $s:B_*(a)$. The proof uses no section safety inference at the fixed tag.

DNorm keeps the displayed heads. The unforced tuple variable and the constant pattern leaves are the first matching representatives at their respective true guards. The only dead intersections are proof premises. Spell therefore keeps $s$ and the two proof alternatives. Read of the source tree recognizes the three nullary frame decodings wherever used, drops the extra scope entry and gives the same subject. Convert at the weakened sharpening compares $s$ to $h[i_0^+]$ by the readings already described, giving the bottom strict equation in that order.

For the auxiliary requests, standalone reflection returns the D boundary equation $g\equiv z$ by DEq. In the coordinate run the moving value procedure on $\tau(r')$ gives an image at $g$. DNorm forces its patch and returns $z$. The second coordinate is $z$ immediately. Read returns $z$ for both. The composed source equality between the two sharpened results yields the D equation $z\equiv z$. The separate Safe call reads the moving procedure and returns safety at $g$. Transfer along the first D boundary comparison gives safety at the actual answer $z$. Thus these roots exhibit both a strict equation with nonidentical original ends and the safety of a variable obtained via a discarded operand.

There is no ordinary suffix after the pair. The D answer, comparison motive and source comparison are

$$
b=J_D(A,a,(y,p).B_*(y),s,y,p),
$$

$$
Q(y,p)=\Pi_{c:U_0} I_{B_*(y)^s}(b^s,h),
$$

$$
q=J(A^s,a,(y,p).Q(y,p),\lambda c:U_0.\mathrm{refl}(s^s),y,p)(c).
$$

In $Q$ and the branch, $c$ binds the extra in the corresponding source data. The D computation $b[i_0]\equiv s$ and the bottom strict equation convert the branch to $Q(a,\rho_a)$. Source lifting beta and application beta give $q[i_0^+]\equiv\mathrm{refl}(s^s)$ with that conversion. The verifier checks the two branch templates, the equation at the specialized endpoints, the whole-domain mark premises and the three typed roots. No projection out of the prescribed display is needed for this comparison.

The requested generic comparison of $\hat b$ and $h$ returns Apart. The first normal term is a lifting with neutral proof $p$. In the second, $v$ has neutral proof $p$ and stays neutral, so the outer lifting is neutral at a product after decoding the result type. Its application stays an application. The root mismatch and two verified reading equations suffice. At $i_0^+$ both readings are the pair $s^s$ and comparison gives Same. This verifies directly why a cut on the two typings is valid but reusing the generic negative verdict is unsound.

## 4. Actual costs and sharing

Use the displayed premises and requests with all their endpoint typings. Use reflexivity at identical fields, structural §6 for term functionality with literal shapes and local falsity at impossible intersections. Use direct computation rows where specified and ordinary trace comparison at the other calls. No speculative instruction trials. The following open supports count free positions after declaration closure, excluding repetition of ambient validity. A C1 symbol occurrence is counted as its frame position. In the smaller rows omit unrelated interfaces and expanded-away list entries, and retain the full lists in the complete run. The level columns separate expressions from full proofs.

| Retained roots | Positions and signature after closure | Expression maximum | Proof maximum |
| --- | --- | --- | --- |
| D visible $b$ with type and labels, before its evidence | $u,l,F,H,a,z,t,y,p$ and $A,B,C$ | 0 | no proof |
| D strict branch proof | $u,l,F,H,a,z,r,\tau,t$ and $A,B,C$ | 0 | 0 |
| D answer including computation and auxiliary requests | all eleven positions of $W$ and $A,B,C$ | 0 | 0 |
| Auxiliary D safety of $z$ alone | $z,r,\tau$ and $C$ | 0 | 0 |
| Imported $e_g$ alone | $z,r,\tau,c_C$ | 1 | 1 |
| Auxiliary source equation $g'\equiv z$ with its specified premises | $z,r,\tau,c_C,c$ | 1 | 1 |
| K proof of $h$ and its instructions | all eleven, three frame positions and $c$ | 1 | 1 |
| Bottom source comparison including proofs | nine ordinary, three frame positions and $c$ | 1 | 1 |
| Generic comparison, path and simultaneous computation together | all fifteen source positions | 1 | 1 |

In the imported equation the annotations for $C$ use $\mathrm{El}_0(c_C)$ with $c_C:U_0$. The level column counts levels of types of written subterms and the closed declaration support as well. The auxiliary D safety uses the application typing and the $M(z)$ prescription, forcing exactly the stated three positions and one symbol. For the package, $r,\tau$ occur only through the moving proof on the D side. The fixed base $t$ already occurs in the body. The generic $h$ uses $c$ even without its instruction. After identification of frame and symbols the full run has eleven ordinary or pair positions, three symbol origins and one extra, with no free shape. The full validity forest also contains the entire corresponding telescopes, even for the smaller subrequests. In the bottom row of strict comparison the specialization list and unspecialized input are accounted for in the generic computation and original forests, not as extra free variables of the expanded bottom derivation.

The D proofs use product application, sums and projections, paths and based lifting, section operations of all three tags, local falsity, boundary, transfer and the fixed base alternative. There are four display templates with patch counts $2,1,2,0$ in the order Hom, $M,E,K_f$, giving two overlap pairs across the templates. The strict package has two section introductions, two agreement positions, one moving generator and one fixed descent before any repeated proof expansion. The extra source work uses the code and decoding rows at zero, a path over $U_0$, and products and lifting up to one. All shape arguments used in comparisons match literally and pattern leaves are unchanged. No equality requires a constrained pattern change or transport of dead equality across a lock. Term functionality uses the literal-shape proof, so there is no quotation of a level-one type. These observations bound every intermediate formation here by one, attained at $U_0$. D attains zero. For L with these data as indices one can take index bound one and certificate bound two, subject to its external collecting and interpretation hypotheses.

For an exact local cost, tabulate both Hom endpoint tests without short circuiting for the generic argument $i$ and its two restrictions. In dimension one the six candidate lists of lengths one and two leave three strict chains, namely the two singletons and the increasing edge. Their truth columns for the two endpoint guards are $(1,0,0)$ and $(0,1,0)$. Filtering by the incoming guards leaves respectively three, one and one chains. Reusing the filtered domains, the two patch loops together visit $2(3+1+1)=10$ admitted chain and position combinations. The intersection admits zero chains. This count concerns these three calls only, excluding label visits and the other evaluation at zero in $M$.

For one concrete sharing decision use lookup proofs of $r,\tau,z$ at $X$, erase identity cuts on those proofs and omit vacuous final conversions at literally identical types. Use the same application and evaluation builders for the standalone D endpoints and the reflected variable procedures. The call on $r'$ returns the lookup proof of $r$ since the lambda ignores its argument. The generator then has exactly the common D typing of $g$. Spell on lookup of $z$ keeps the original typing, so memoizing on those handles allows the comparison for reflection and the transfer to $z$ to use one D equation with two incoming references. Under unfolding these uses count twice. A different typing proof would require a separate proof cache entry. In the generic interval domain the corresponding $g$ needs weakening and its proof has a different scope. Likewise the source branch reading at the specialized proof can be shared between Read and the right side of Convert. The generic Apart record cannot supply that reading. The occurrence procedure of Theorem S §6 counts every repeated formation and retained list even when the template counts above coincide. These are actual support and level calculations for the stated choices, without a total running time estimate.

## 5. External right extension

Restrict to the constant and project the first component of $E(a)$ pointwise. As $a$ varies it gives a leg $F l u\to F$ with the specified endpoints. To interpret it use D §4 on simplicial sets, with interval the nerve of $[1]$, diagonal paths, $D$ that interval with full safe subobject and identity line, and $P$ the terminal family. Set $z=0,t=1,r=0$ and $\tau$ constantly the constant edge at zero. Use nerves of orders

$$
A=[2],\quad B=[1],\quad C=[3],\quad u=(0,1,1),\quad l=(0,1),\quad F=(0,1,3).
$$

Interpret $H$ by the unique inequalities $l(u(a))\le a$. These assemble since both endpoints are monotone. The recovered leg at $a=2$ is the proper arrow $1\to3$. Put $R=Fl$. For every $b$ the outgoing comma consists of $x$ with $b\le u(x)$, exactly $l(b)\le x$. The cone of $R(b)$ applies $F$ to these inequalities. Its component at $b=u(a),x=a$ is the extracted leg.

For every competitor $k:B\to C$, the map using this leg is

$$
\mathrm{Nat}(k,R)\longrightarrow\mathrm{Nat}(ku,F).
$$

It sends $k\le R$ to $ku\le Ru\le F$. Conversely evaluate the given inequality at $l(b)$ and use $ul=1_B$. This gives $k(b)\le R(b)$. Both composites are identities since parallel transformations in an order are unique. For a varying competitor on any parameter simplex the same formulas are monotone. An inequality between monotone diagrams extends uniquely on the product with the interval, since a mixed comparison follows by monotonicity on the lower side followed by the upper endpoint inequality. This proves the component formulas on the full parameter diagrams and compatibility with their restrictions. Thus $R$ with this particular leg is the right Kan extension here.

This last argument uses the order data. For general categorical data one needs stable limiting cones on the outgoing commas and representation and assembly as in A §5, or the comparison on all competitors with the specified leg. For a higher interpretation of the original path one additionally needs a common C1 realization of the frame, extras and proof operations with the relevant restriction comparisons. D §4's diagonal reading alone collapses path information. Neither the extracted mark nor the erasure of $c$ supplies universality or these higher comparisons.
