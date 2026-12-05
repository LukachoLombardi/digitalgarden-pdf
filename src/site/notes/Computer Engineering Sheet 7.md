---
{"dg-publish":true,"permalink":"/computer-engineering-sheet-7/","dg-note-properties":{}}
---

# Ex 7-1
## a)
<iframe src="/img/user/Xournal++/Computer%20Engineering%20Sheet%207-05-12-2026.pdf" width="100%" height="900px" title="Computer Engineering Sheet 7-05-12-2026" style="border:1px solid #ccc;"></iframe>

##  b)

# Ex. 7-2
## a)
### i)
3-AM
### ii)
1.5-AM
### iii)
0-AM
### iv)
1-AM

## b) 
$$\displaylines{\left(ab23+\left(c-1\right)\right)+\frac{1}{54b+a}=\\ \\ \left(a\cdot b\cdot23+c-1\right)+1\div\left(54\cdot b+a\right)=\\ \\ \text{in reverse functional operator notation (switch order only where necessary):}\\ \\ \left(\left(\left(\left(\left(a,b\right)\cdot,23\right)\cdot,\left(c,1\right)-\right)+\right),\left(1,\left(\left(54,b\right)\cdot,a\right)+\right)\div\right)+\\ \\ \text{reverse polish notation:}\\ \\ ab\cdot23\cdot1c-+\left(1\right)54b\cdot a+\div+}$$

In nested words: an addition, between a division, between $1$ and an addition, between $a$ and a multiplication, between $54$ and $b$, and an addition, between a subtraction, between $c$ and $1$, and a multiplication, between $23$ and and a multiplication, between $b$ and $a$.

Reverse sequential order: multiply $a$ and $b$, multiply with $23$, add $1$ subtracted by: $c$, add $1$ divided by: $a$ added with: $b$ multiplied with $54$.

Reinterpret back into original infix notation:
$$=\left(ab23\right)+\left(c-1\right)+\left(\frac{1}{a+54b}\right)$$
A calculator using RPN could be implemented as any type of n-AM, but is at least a 0-AM (Stack Machine). RPN corresponds perfectly to a sequence of push and arithmetic operations that work on a stack with fixed operand sources (not technically registers) at the very top.
## c)
### i)
add t, a, b
srl t, 1
mov x, t
sub t, a, t
sub x, b, x
mult t, t, t
mult x, x, x
add t, t, x
srl t, 1

### ii)
$$\displaylines{\sigma^2=\left(\left(a-\mu\right)^2+\left(b-\mu\right)^2\right)\left(\gg1\right)\\ \\ \mu=\left(a+b\right)\left(\gg1\right)\\ \\ \Rightarrow\sigma^2=\left(\left(a-\left(a+b\right)\gg1\right)^2+\left(b-\left(a+b\right)\gg1\right)^2\right)\gg1\\ \\ \text{RPN:}\\ \\ aba+-\gg\left(sqr\right)bba+-\gg\left(sqr\right)+\gg}$$

push a
push b
push a
add
sub
shr

pop t
load t
load t
mult

push b
push b
push a
add
sub
shr

pop t
load t
load t
mult

add
shr

pop x
