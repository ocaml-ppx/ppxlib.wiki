## Agenda

- 0.31.0 release:
    - Good timing: OCaml 5.1 has just been released. Now our 5.1 support bug fix is due.
    - The release will also unblock `ppx_trace`.
  - Changelog description: What's worth highlighting?
    - The bug fix.
    - Opting in to unused code warnings (new cli-flag).
    - What else?
  - Which PRs should we merge before the release?
  - Who of us takes care of the release?
- OCaml `trunk` support:
    - Let's discuss https://github.com/ocaml-ppx/ppxlib/pull/451
    - We also need `ocaml-compiler-libs` compat: https://github.com/janestreet/ocaml-compiler-libs/pull/9.
- Bump OCamlformat:
    - https://github.com/ocaml-ppx/ppxlib/pull/455
    - Let's discuss the `trunk` branch maintenance burden also wrt upgrading ocamlformat.
    - An ocamlformat bump is good motivation to merge all PRs first 😎
        - Which PRs need review?
- Discussion about each open PR:
    - Add tests for parsing longident's with . Should we close it? Merge it?
    - cumbersome flag attributes: PE thinks we should merge it
    - Replace Caml with Stdlib
- Deprecation of OMP (`ocaml-migrate-parsetree`)
  - Let's briefly discuss the "plan":
    - We write a communication on discuss.  
    - No further compiler support.
    - Deprecation as a tool in [the Platform](https://ocaml.org/docs/platform): We move it from Sustain stage to Deprecate Stage.


## Present

- [x] Sonja
- [x] Paul-Elliot
- [x] Carl
- [x] Burnley

## Notes

### `trunk` support

Currently, two repos need to be pinned to compile Ppxlib with OCaml `trunk`: `ocaml-compiler-libs` and Ppxlib itself.

#### ocaml-compiler-libs PR

We need the [PR on ocaml-compiler-libs](https://github.com/janestreet/ocaml-compiler-libs/pull/9) to be merged and released.

<span style="color:green;"><ins>Action-point</ins></span> Carl: Carl looks into who at Jane Street can do that.

#### Ppxlib migrations

There are two new Parsetree changes for which Ppxlib needs migrations.

##### Open local types

[What we discussed on the PR](https://github.com/ocaml-ppx/ppxlib/pull/451#issuecomment-1725194837) sounds good to everyone:
> It's not necessary to spend time improving those migrations. With the current migrations, the lack of local open types support will only be there before we bump the AST to 5.2. That will be at the end of the 5.2 RC phase / beginning of 5.2 stable release. Before getting into those release phases, people tend to only test and benchmark trunk on existing code. So before those release phases, it's important that we make Ppxlib compatible with 5.2 for existing code, but we don't need to support its new syntax features. Once the new compiler is stably released, we bump the AST and people will be able to use the new compiler features -including local open types- in conjunction with Ppxlib.

##### Syntactic arity support

At Jane Street, they're already looking into bumping the AST for this change. It will be interesting to know what the impact on their PPXs will be.

On our side: Same argumentation as for Open local types: The down -> up round-trip doesn't matter much. What we really want to be careful about is the up -> down round-trip. Also, that round-trip doesn't happen yet, it will happen once we bump the AST, i.e. when 5.2 gets released. Ideally, we'd add tests for the up -> down round-trip and fix the migrations now, also to ask the compiler PR author for help now that the change is fresh on his mind. However, due to lack of time:

<span style="color:green;"><ins>Action-point</ins></span> now Sonja or Paul-Elliot: Merge the PR as is.

<span style="color:green;"><ins>Action-point</ins></span> later: Come up with a test workflow to test the up -> down round-trip before bumping the AST. It should be possible to get the up -> down migrations done "manually", i.e. with `Select_ast`.


### 0.31.0 release:

Sonja takes care of it this time. Next time, it's Paul-Elliot.

Highlights for the release notes:
- The bug fix.
- Opting in to unused code warnings (new cli-flag).
- Support for `path_arg` argument

Also write on discuss about the newunused code warnings flg.

No PRs need to be merged before releasing.

<span style="color:green;"><ins>Action-points</ins></span> Sonja cuts the release, writes the ocaml.org release notes with the discussed highlights and, if time, writes about the opting in to unused code warnings on discuss.

### Open PRs

After the release, we'll take care of the PRs that have piled up. General PRs:

<span style="color:green;"><ins>Action-point</ins></span> Paul-Elliot rebases and merges https://github.com/ocaml-ppx/ppxlib/pull/408.

<span style="color:green;"><ins>Action-point</ins></span> Carl rebases and merges https://github.com/ocaml-ppx/ppxlib/pull/445

We've discussed two more PRs:
- https://github.com/ocaml-ppx/ppxlib/pull/427. That PR contains a breaking change. We can have a quick look at the current ppx-universe if people would be affected, but we think we can merge it. We'll need to be extra careful in the next release then.
- https://github.com/ocaml-ppx/ppxlib/pull/111. This PR has been open forever. It adds tests. Why don't we just merge it?

<span style="color:green;"><ins>Action-point</ins></span> anyone: Have a quick look at and then merge https://github.com/ocaml-ppx/ppxlib/pull/427 and https://github.com/ocaml-ppx/ppxlib/pull/111.

For the two error reporting PRs: Burnley and Paul-Elliot have worked on updating the documentation reflecting the change.

<span style="color:green;"><ins>Action-point</ins></span> Paul-Elliot finishes updating the errpr reporting documentation.

<span style="color:green;"><ins>Action-point</ins></span> Burnley reviews that change

<span style="color:green;"><ins>Action-point</ins></span> Paul-Elliot merges the two PRs, possibly after pinging Sonja and her reviewing


### Deprecation of OMP (`ocaml-migrate-parsetree`)

We've discussed what [the Platform](https://ocaml.org/docs/platform) is.

We've agreed to finally deprecate OMP by doing the following:
 - We communicate about it on discuss to make sure our impression that the whole community is behind it is right.
 - No further compiler support.
 - Deprecation as a tool in the Platform: We move it from Sustain stage to Deprecate Stage.

<span style="color:green;"><ins>Action-point</ins></span> Sonja takes care of this