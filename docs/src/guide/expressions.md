# Evaluating expressions

A PALS lattice may write numeric values as mathematical *expressions* —
`0.3 * r_electron`, `a_const^2`, `mass_of("proton")`. When
`parse_and_expand_pals` expands a lattice it evaluates every such expression to
a plain number — across the expanded views (**`expanded`** and
**`full_expanded`**, which hold the same values) and **`adjunct`** — so the
expanded lattice is fully numeric and ready for a simulation program to consume.
The `original` and `combined` views always keep the expression text exactly as
written. The one exception in `adjunct` is a controller's control expression,
which keeps its text and gets its number beside it (see
[Controllers](#controllers)).

```julia
import PALSParserJ as pj

lat = pj.parse_and_expand_pals("ex.pals.yaml")

# `combined` keeps the source text; the evaluated number is downstream of it.
pj.to_yaml_string(lat.combined)   # length: 0.3 * r_electron
pj.to_yaml_string(lat.expanded)   # length: 8.4538209614999992e-16
```

Only scalars that are genuine expressions are touched. Names that happen to sit
where a value could go — element and line references in a `line:`, `kind:`
names, booleans — are not expressions and are left untouched.

## What gets evaluated, and when

Two kinds of expression are evaluated to a number in the expanded tree:

- **Immediate** expressions — a bare value such as `length: 0.3 * r_electron`.
  Each is evaluated once, at its place in the `facility` (or `post_expansion`)
  list, and keeps that value even if what it uses changes later.
- **Deferred** expressions wrapped in `expr(...)`, such as
  `Kn1: expr(3.74 * a_var)`. These are evaluated lazily: only when a value
  being evaluated needs one, and then all of them at the end of expansion.

In the expanded tree both kinds are numbers. To tell them apart, follow a value
back to its source text with `original_node` (see
[Lattices](lattices.md)).

Because deferred expressions are evaluated lazily, one may name a variable or
element parameter defined *later* in the list. That is only an error if the
deferred expression has to be evaluated before the thing it names is defined,
for example because an immediate expression needs it:

```yaml
- variables:
    - var_a: expr(2 * var_b)   # fine: var_b is defined before anything needs var_a
    - var_b: 0.3
    - var_c: 3 * var_a         # 1.8
    - var_d: expr(var_e)
    - var_f: var_d             # error: var_d needs var_e, which is not yet defined
    - var_e: 0.7
```

The error shows up in `lat.problems`, and the value is left as text.

`random()` and `random_gauss()` draw a new number each time they are
evaluated, so expanding the same lattice twice gives different values unless a
`random_seed` statement fixes the sequence. Random number functions may only be
used in **immediate** expressions. One in a deferred expression — an `expr(...)`
value, a deferred `set` value, or a controller's control expression (which is
always deferred) — is reported as a problem in `lat.problems`.

A deferred expression may still use a variable whose immediate value was drawn.
The variable keeps the number it drew, so every use sees the same number:

```yaml
- variables:
    - err: 1e-4 * random_gauss()     # drawn once, here
- q1: {kind: Quadrupole, MagneticMultipoleP: {Kn1: expr(1 + err)}}  # fine
- q2: {kind: Quadrupole, MagneticMultipoleP: {Kn1: expr(1 + err)}}  # same number as q1
- q3: {kind: Quadrupole, MagneticMultipoleP: {Kn1: expr(1 + random_gauss())}}  # problem
```

## Grammar

The expression grammar is the arithmetic you would expect:

- operators `+` `-` `*` `/` `^`, with the usual precedence;
- `^` (power) is **right-associative**, so `2^3^2` is `2^(3^2) = 512`;
- a unary sign binds *looser* than `^`, so `-2^2` is `-(2^2) = -4`, while a
  signed exponent still works: `2^-2` is `2^(-2) = 0.25` — the Fortran/Bmad
  convention used across the ecosystem;
- parentheses group sub-expressions.

## Built-in constants

The named physical constants below are available in every expression. Their
values come from
[AtomicAndPhysicalConstantsCLib](https://github.com/pals-project/AtomicAndPhysicalConstantsCLib)
(a C++ mirror of
[AtomicAndPhysicalConstants.jl](https://github.com/bmad-sim/AtomicAndPhysicalConstants.jl),
CODATA 2022), so PALS shares one set of numbers with the rest of the toolchain.

| Constant | Meaning |
| --- | --- |
| `pi` | π |
| `c_light` | speed of light |
| `h_planck` | Planck constant |
| `hbar` | reduced Planck constant |
| `k_boltzmann` | Boltzmann constant |
| `r_electron`, `r_proton` | classical electron / proton radius |
| `e_charge` | elementary charge |
| `mu_0`, `epsilon_0` | vacuum permeability / permittivity |
| `classical_radius_factor` | 1 / (4π ε₀ c²) |
| `fine_structure` | fine-structure constant |
| `n_avogadro` | Avogadro constant |

## Functions

Standard math functions are available: `sqrt`, `exp`, `log`, `abs`, `sign`,
`factorial`; the trigonometric and hyperbolic families and their inverses
(`sin`, `cos`, `tan`, `cot`, `sinc`, `asin`, `acos`, `atan`, `atan2`, `sinh`,
`cosh`, `tanh`, `coth`, `asinh`, `acosh`, `atanh`, `acoth`); and the rounding
helpers `int` (toward zero), `nint` (nearest), `floor`, `ceiling`, and
`modulo(x, p)`.

### Particle-data functions

`mass_of`, `charge_of`, and `anomalous_moment_of` look a particle up by name and
return its mass (eV), charge (units of `e`), or anomalous magnetic moment. **The
species name must be quoted** (single or double quotes); an unquoted name is an
error. A mass number must carry a leading `#` — write `"#3He"`, not `"3He"`.
Quoting also lets that `#` be written without tripping YAML's comment rule:

```yaml
m_e:     mass_of("electron")
q_he:    charge_of("helion")
b_const: 0.45 * mass_of("#3He")
```

The argument may also be a **user constant or variable whose value is a species
name**, passed by name (without quotes), so one definition can fix the species
and every expression refer to it:

```yaml
- constants:
    species: "#3He"                  # a species-valued constant
    b_const: 0.45 * mass_of(species) # resolves species -> "#3He"
```

Such a species-valued constant may also be referenced **directly** wherever a
species name is expected: a bare identifier used as a parameter value is
replaced by the constant's species string in the expanded tree.

```yaml
- begin:
    kind: BeginningEle
    ReferenceP:
      species_ref: species           # -> "#3He" in `expanded`
```

## User constants and variables

A lattice can define its own constants and variables and refer to them by name
from later expressions. Both the full form and the compact form are recognised:

```yaml
facility:
  # Full form.
  - r_scaled:
      kind: constant
      value: 0.3 * r_electron
  # Compact form (a seq of single-key maps, or a plain map — both accepted).
  - constants:
      a_const: 0.3 * r_electron
      b_const: 0.45
  - variables:
      a_var: a_const^2          # may reference an earlier definition
```

Definitions are resolved in dependency order, so a later value may reference an
earlier one (`a_var` uses `a_const` above). A reference that cannot be resolved,
or a genuine cycle, leaves the value as text rather than raising.

## Element-parameter references

An expression may also reference another element's parameter by name, using the
`element>group.sub. … .param` syntax (the same parameter path used elsewhere in
the standard). It resolves to that parameter's value, itself evaluated as an
expression:

```yaml
- thingB:
    kind: Sextupole
    MagneticMultipoleP:
      Kn2L: 0.1
- DH1A:
    kind: Bend
    BendP:
      edge_int2: 0.02 * thingB>MagneticMultipoleP.Kn2L   # → 0.002
```

The reference names one specific element (an exact name — pattern matching is
not used in a value expression) and its full parameter path. As with any other
reference, one that cannot be resolved leaves the value as text.

## Controllers

A `Controller` element bundles expressions that drive lattice parameters. Its
`variables:` form a symbol table *scoped to that controller*, and each
`controls:` entry pairs a `parameter` target with an `expression`. During
expansion the controller variables are evaluated against that scoped table and
replaced by their values. Each control keeps its `expression` as written, so the
controller still says how it depends on its variables, and the number that
expression evaluates to is added beside it as `value`. Controller variables may
reference one another and, via the `controller>variable` syntax, variables of
another controller. As written:

```yaml
- ps27:
    kind: Controller
    control_type: ABSOLUTE
    variables:
      cur1: 0.023
      cur2: cur1 / c_light      # references an earlier controller variable
    controls:
      - parameter: Qa.*>MagneticMultipoleP.Ks2L
        expression: 0.075*sin(cur1) + 0.3*cur2
      - parameter: Qc>MagneticMultipoleP.Kn0
        expression: 0.01 + cur1^2
```

and in `adjunct`, where controllers end up after expansion:

```yaml
- ps27:
    kind: Controller
    control_type: ABSOLUTE
    variables:
      cur1: 0.023
      cur2: 7.671974189557498e-11
    controls:
      - parameter: Qa.*>MagneticMultipoleP.Ks2L
        expression: 0.075*sin(cur1) + 0.3*cur2   # kept as written
        value: 0.001724847939538586              # what it evaluates to
      - parameter: Qc>MagneticMultipoleP.Kn0
        expression: 0.01 + cur1^2
        value: 0.010529
```

A control whose expression cannot be evaluated gets no `value`. The `parameter` target specification and
`control_type` are names, not expressions, and are left untouched.

## Evaluating a single expression

`evaluate_pals_expression` evaluates one expression string on its own and
returns a `Float64`. It is handy for quick checks and for reusing the same
grammar outside a lattice:

```julia
pj.evaluate_pals_expression("3.75e7 / c_light^2")   # 4.172…e-10
pj.evaluate_pals_expression("mass_of(\"electron\")") # 510998.95069…
pj.evaluate_pals_expression("expr(2 * pi)")          # 6.283…
```

This evaluates a *standalone* string, so user-defined constants and variables
are **not** in scope — use `parse_and_expand_pals` for whole-lattice
evaluation, whose expanded trees already have every expression resolved. It
throws `ArgumentError` when the string is not evaluable: a parse error, an
unknown identifier or species, an unquoted species name, or a non-finite
result. `random()` and `random_gauss()` draw the next number each call.

A runnable version of these examples is in `examples/evaluate_expressions.jl`.
