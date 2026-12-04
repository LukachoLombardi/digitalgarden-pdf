---
{"dg-publish":true,"permalink":"/maths-2-problem-types/","dg-note-properties":{}}
---

## Trig Table
![Pasted image 20261015094243.png](/img/user/Attachments/Pasted%20image%2020261015094243.png)

## Trig identities
![Pasted image 20261124141106.png](/img/user/Attachments/Pasted%20image%2020261124141106.png)
## Basic Integration Rules
<iframe src="/img/user/Xournal++/Integration%20Rules.pdf" width="100%" height="900px" title="Integration Rules.pdf" style="border:1px solid #ccc;"></iframe>

TODO: kth complex n-power solutions, Eigenvalues, Eigenvectors, Diagonalization, diagonalizability (geometric multiplicity sum), Inverses, 2x2 Inverse trick, square matrix powers (spectral mapping th.), 3x3 Jordan steps, partial fraction decomposition, adjunct matrix ( + cofactor matrix), Rotationskörper Volumen und Flächeninhalt, arc length of function, arc length of n-D functions, area of n-D functions, pointwise and uniform suquence convergence (also look at x moving intervals dependent on n), expression of function as geometric series (denominator shenanigans), convergence of geometric series (q rule and ratio test, difference between open and closed interval of convergence), lhopitals rule, general subspace criterion, change for vector space-ness for given domain and codomain, vector space transformation matrices, simplified 1d basis/subspace projection, gram-schmidt process, check if vector set is subspace, inner scalar product criteria, check if linear mapping, linear mapping basis transformations
## Recursive Integration by parts
Integrate until you see the original integral again. Assign it to a variable $I$ and substitute it into your (probably most current) term. Move your $I$'s to one side and solve for $1I$. e.g.
$$
I = \int e^x cos(x)dx
\\\\
...
\\\\
I = e^x cos(x) + (e^xsin(x)-\int e^x cos(x))dx
\\\\
I = e^xcos(x) + (e^xsin(x)- \textbf{I})dx
\\\\
2I = e^x(cos(x)+sin(x))
\\\\
I = \frac{e^x (\cos(x) + \sin(x))}{2} + C
$$
## Midterm 2 specifics
- show if U is subspace of some V subseteq R^n, U defined through some kernel property. Use (A+B)v = Av+Bv definition.