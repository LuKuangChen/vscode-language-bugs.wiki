Not every grammarly correct BUGS program (i.e. a model) is a valid model. In the community of Programming Language, the validity of programs is typically specified with a type system. The goal of this page is to "reverse engineer" the type system of the BUGS programming language.

## What did the OpenBUGS manual say about the validity of models?

The manual implies that every textual representation of a model (i.e. a program) corresponds to one graphical representation (i.e. graphical models). From this correspondence and the properties of graphical models, I inferred the following requirements for BUGS programs:

- Variable *dependency* is a strict partial order.

Other constraints

- "In general multivariate nodes can not be censored, the multivariate normal distribution is exempted from this restriction."
- In the truncated distribution `x ~ dnorm(mu, tau)T(lower, upper)`, if x, mu, tau, lower and upper are all unobserved, then lower and upper must not be functions of mu and tau.
- The set of scalar values and the set of vector values are disjoint.
- Only `log`, `logit`, `cloglog`, and `probit` can be used as a link function.
- "On the left-hand-side of a relation, an expression that always evaluates to a fixed value is allowed for an index, whether it is a constant or a function of data."
- "On the right-hand-side [of a relation] the index can be a fixed value or a named node"
- "Functions of unobserved nodes are not permitted to appear directly as an index term"

[TODO: Data transformations and after]