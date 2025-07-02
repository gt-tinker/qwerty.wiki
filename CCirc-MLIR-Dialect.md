# CCirc MLIR Dialect Spec

This document describes our `CCirc` MLIR dialect aimed to replace mockturtle's XAG.

## Types

There is only one type:

* `Wire`: A one-bit wire

We choose not to use the existing `i1` type in MLIR because a circuit wire should not be usable as an `scf.if` condition or an operand to an `arith` op.

## Ops 

```
AND
OR
XOR
NOT <-- start with this one
rotate_right (Rotr)
rotate_left (Rotl)
```
