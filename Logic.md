This is a folder of functions that deal with booleans.

***

# Isbool(P)
`I_{sbool}\left(P\right)=\left\{P=0:1,P=1:1,0\right\}`

Outputs whether the input numeral is a boolean.

Inputs: Numeral(?)
Outputs: Boolean

***

# eqlogic(P,Q)
`e_{qlogic}\left(P,Q\right)=\left\{I_{sbool}\left(P\right)I_{sbool}\left(Q\right)=1:\left\{P=Q:1,0\right\},0\right\}`

Outputs whether the two booleans are the same (essentially an xnor gate).

Inputs: Boolean, Boolean
Outputs: Boolean

***

# Not(P)
`N_{ot}\left(P\right)=\left\{I_{sbool}\left(P\right)=1:1-P\right\}`

Isomorphic to the NOT gate.

Inputs: Boolean
Outputs: Boolean

***

# And(P,Q)
`A_{nd}\left(P,Q\right)=\left\{I_{sbool}\left(P\right)I_{sbool}\left(Q\right)PQ=1:1,0\right\}`

Isomorphic to the AND gate.

Inputs: Boolean, Boolean
Outputs: Boolean

***

# Or(P,Q)
`O_{r}\left(P,Q\right)=\left\{P=1:1,Q=1:1,0\right\}`

Isomorphic to the OR gate.

Inputs: Boolean, Boolean
Outputs: Boolean

***

# Xor(P,Q)
`X_{or}\left(P,Q\right)=\left\{A_{nd}\left(P,Q\right)=1:0,O_{r}\left(P,Q\right)\right\}`

Isomorphic to the XOR gate.

Inputs: Boolean, Boolean
Outputs: Boolean

***

# Implies(P,Q)
`I_{mplies}\left(P,Q\right)=\left\{P=1:\left\{I_{sbool}\left(Q\right)Q=0:0,I_{sbool}\left(P\right)I_{sbool}\left(Q\right)=1:1\right\},I_{sbool}\left(P\right)I_{sbool}\left(Q\right)=1:1\right\}`

Outputs true unless the first boolean is true and the second one is false.

Inputs: Boolean, Boolean
Outputs: Boolean