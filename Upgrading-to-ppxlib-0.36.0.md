In ppxlib `0.36.0` the internal AST was [bumped from 4.14 to 5.2](https://github.com/ocaml-ppx/ppxlib/pull/514). The changes to the AST are described below which should help ppx authors upgrade to the latest ppxlib.

## Functions

### Old Representation

The main change to the parsetree is the representation of functions. In OCaml _before_ `5.2.0` functions were always represented in the parsetree with single-arity. For example, a simple three-argument function was represented as nested `Pexp_fun` constructors.

```ocaml
(* Expression *)
fun x y z -> ...

(* Parsetree *)
Pexp_fun(x, Pexp_fun (y, Pexp_fun(z, ...)))
```

Additionally, pattern-matching functions used the `Pexp_function` node to distinguish them from other functions.

```ocaml
(* Expression *)
function A -> ... | B -> ...

(* Parsetree *)
Pexp_function ([ case A; case B ])
```

### New Representation

Since OCaml `5.2.0` (and ppxlib `0.36.0`) all of these functions now map to a single AST node `Pexp_function` (note, this is the same name as the old cases function). The first argument is a list of parameters. The function we saw earlier:

```ocaml
(* Expression *)
fun x y z -> ...

(* Parsetree *)
Pexp_function([x; y; z], _constraint, body)
```

And the `body` is where we can either have _more_ expressions (`Pfunction_body expr`) or cases (`Pfunction_cases cases`). With the body able to express both expressions and cases, our `function` from before can be represented with an empty list of parameters follow bu the `Pfunction_cases` function body constructor.

```ocaml
(* Expression *)
function A -> ... | B -> ...

(* Parsetree *)
Pexp_function([], _, Pfunction_cases ([case A; case B]))
```

## Local Module Opens for Types

Another feature added in OCaml `5.2.0` was the ability to locally open modules in type definitions. 

```ocaml
module M = struct
  type t = A | B | C
end

type t = Local_open_coming of M.(t)
```

This has a `Ptyp_open (module_identifier, core_type)` AST node. Just like normal module opens this does create some syntactic ambiguity about where things come from inside the parentheses.
