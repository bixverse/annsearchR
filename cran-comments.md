## Update

This is an update from 0.1.0 to 0.5.0. Versions 0.2.0 to 0.4.0 were only
released on GitHub and r-universe. User-visible changes since 0.1.0:

- New `PipnnIndex` class and `knn_graph_nndescent()` function.
- Indices saved to disk with 0.1.0 need rebuilding. `load_ann_index()` stops
  with an error on them.
- `NNDescentIndex` takes `epsilon` in place of `ef_search`.
- The repository and website moved from the GregorLueg GitHub account to the
  bixverse organisation. The maintainer is unchanged.

## Reverse dependencies

None on CRAN.

## Rust

The setup is the same as in 0.1.0:

- All crates are vendored in `src/rust/vendor.tar.xz` (xz compressed) and the
  build runs `cargo build --offline -j 2`, so nothing is downloaded at install.
- `CARGO_HOME` points into `src/.cargo` during the build and is removed
  afterwards, so nothing is written to the user's home directory.
- The rustc and cargo versions are printed by `configure` before compilation.
- Authors and licences of all vendored crates are in `inst/AUTHORS` and
  referenced from the `Authors@R` and `Copyright` fields.

The tarball is 7.8 MB, almost all of it the vendored crates.

## R CMD check results

0 errors | 0 warnings | 0 notes, apart from the HTML Tidy note on runners
without `tidy`.

- GitHub Actions: Ubuntu (R release and devel, rustc stable and 1.90.0),
  macOS arm64 (R release), Windows (R release and devel).
- win-builder: R-devel.
- Local: macOS arm64, R 4.6.1.

The installed size is 16.5 MB on macOS arm64, of which `libs` is 15.3 MB: the
statically linked Rust library.
