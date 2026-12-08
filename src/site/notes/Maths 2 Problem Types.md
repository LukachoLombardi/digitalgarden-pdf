---
{"dg-publish":true,"permalink":"/maths-2-problem-types/","dg-note-properties":{}}
---

# Trig Table
![Pasted image 20261015094243.png](/img/user/Attachments/Pasted%20image%2020261015094243.png)

# Trig identities
![Pasted image 20261124141106.png](/img/user/Attachments/Pasted%20image%2020261124141106.png)
# Basic Integration Rules
<iframe src="/img/user/Xournal++/Integration%20Rules.pdf" width="100%" height="900px" title="Integration Rules.pdf" style="border:1px solid #ccc;"></iframe>

# Finding Eigenvalues and Eigenvectors
## Finding Eigenvalues
For a given matrix $A$, the eigenvalues are the roots of the characteristic polynomial yielded by $det(A-\lambda I)$. These roots, as always, are found by setting the polynomial to $0$ and solving for $\lambda$. Rearrange into factor form to read of eigenvalues and their algebraic multiplicities.
## Algebraic multiplicity
How often the root factor appears in the polynomial, i.e. its degree.
## Finding Eigenvectors
Take each eigenvalue $\lambda_{k}$ and solve $A-\lambda_{k} I = 0$. The eigenspace is formed by all linearly independent eigenvectors $\neq \mathbf{0}$ found this way.
## Geometric multiplicity
How many eigenvectors are associated with a given eigenvalue, i.e. found through it. An eigenvalue is **defective** if $m_g \neq m_a$, i.e. its algebraic multiplicity does not match the number of vectors occurring for it.
# Matrix diagonalization
A square matrix $A$ can be decomposed into $A = PDP^{-1}$ where P is a matrix containing $A$'s eigenvectors as columns and D is a diagonal matrix containing the eigenvector's associated eigenvector on the diagonal of the same column. 

$P^{-1}$ has to be computed manually, but is not often asked for in exercises.
## Diagonalizability
A matrix $A$ is diagonalizable if, and only if, it is square ($m=n$) and the sums of its algebraic and geometric multiplicities are equal to each other and the rank of the matrix (at least $rank(A)$ eigenvalues, none defective).
# 2x2 inverse shortcut
A 2x2 matrix's $A=\begin{pmatrix}a & b\\ c & d\end{pmatrix}$ determinant is given by $det(A) = ad-bc$. It's inverse can be calculated for $det(A) \neq 0$ using $A^{-1}=\frac{1}{det(A)}\begin{pmatrix}d & -b\\ -c & a\end{pmatrix}$.
# Complex power equations
Equations of the form $c^n = s$ (with $c,s\in \mathbb{C}$)  solved for $c$ produce exactly $n$ results $c_{k\in[0,n-1]_{\mathbb{N}}}$.
Use exponential form:
$$
c^n = re^{i\phi} \ | \sqrt[n]{} \\
c_0 = \sqrt[n]{r} e^{i\phi\frac{1}{n}}
$$
The solutions $c_k$ lie equally distributed on the complex-real circle with $\phi_{k}\in[0,2\pi]_{\mathbb{R}}$.
The first solution $c_0$ is yielded by taking the nth root.

The spacing between solutions $c_k$ and $c_{k+1}$ is $p = \frac{2\pi}{n}$ (simply the angle each "space" between two solutions gets on the circle for $n$ solutions).

Generalized into one formula: 
$$
c^{n}=re^{i\phi}\Rightarrow c_{k}=\sqrt[n]{r}e^{i\frac{\phi+2\pi k}{n}}
$$
# Recursive Integration by parts
Integrate until you see the original integral again. Assign it to a variable $I$ and substitute it into your (probably most current) term. Move your $I$'s to one side and solve for $1I$. e.g.
$${{{\displaylines I=\int e^{x}cos(x)dx\\ {}\\ ...\\ {}\\ I=e^{x}cos(x)+(e^{x}sin(x)-\int e^{x}cos(x))dx\\ {}\\ I=e^{x}cos(x)+(e^{x}sin(x)-\textbf{I})dx\\ {}\\ 2I=e^{x}(cos(x)+sin(x))\\ {}\\ I=\frac{e^x (\cos(x) + \sin(x))}{2}+C}}}$$
# QR Decomposition
**Any given matrix $A$** can be decomposed into $A=QR$, where $Q$ is an orthogonal and $R$ is a upper triangular matrix. 

Find $Q$ by forming an orthogonal basis of $A$ using the Gram-Schmidt process. 
Then calculate $R=\overline{Q^{T}} A$ .
$\overline{Q^{T}} = Q^T = Q^{-1}$ for **real** orthogonal matrices. For complex ones, it is generally not (QRD doesn't depend on it though).

Finally write $A = QR$.
# Schur Decomposition
**A square matrix $A$** can be decomposed into $A = QT\overline{Q^{T}}$. $Q$ is a unitary matrix, meaning $\overline{Q^T} = Q^{-1}$, even for *complex* matrices. $T$ is an upper triangular matrix.



Algorithm by Hand. For each step $k$:
- Find an eigenvalue $e$ and eigenvector $v$ of $A_{k}$
- Normalize $v$
- Extend it to an orthonormal basis $Q_k$. 
	- This does *not* require applying the Gram-Schmidt process to any specific vectors or property vectors of $A$. Find orthogonal vectors by hand, using the cross-product or by applying Gram-Schmidt to the unit vectors.
- Compute $\overline{{Q_k}^{T}} A Q_k$
	- This will yield the form $\begin{pmatrix}\lambda_1 & 0\\ 0 & A_{k}\end{pmatrix}$
# TODO
- complex number representations and conversions (standard form, polar, exponential)
- Inverses
- square matrix powers and properties (spectral mapping th.)
- 3x3 Jordan steps
- partial fraction decomposition
- adjunct matrix ( + cofactor matrix)
- Rotationskörper Volumen und Flächeninhalt
- arc length of function
- arc length of n-D functions
- area of n-D functions
- pointwise and uniform suquence convergence (also look at x moving intervals dependent on n)
- expression of function as geometric series (denominator shenanigans)
- convergence of geometric series (q rule and ratio test, difference between open and closed interval of convergence)
- lhopitals rule
- general subspace criterion
- change for vector space-ness for given domain and codomain
- vector space transformation matrices
- simplified 1d basis/subspace projection
- gram-schmidt process
- check if vector set is subspace
- inner scalar product criteria
- check if linear mapping
- linear mapping basis transformations
- simplified vector combinations for columns of transformation
- basis transformations