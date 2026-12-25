Stackpulse fork of [mstange/samply](https://github.com/mstange/samply) at `1920bd32c569de5650d1129eb035f43bd28ace27`.
This release includes [a backport](https://github.com/pablogsal/wholesym/commit/4b9b62c986973c946751167ce638d76dc12c6f79). The API names are unchanged. The registry names use the `-stackpulse` suffix.
See [fork maintenance](https://github.com/pablogsal/wholesym/blob/main/FORK.md).

---

# samply-debugid

This crate allows generating [`debugid`s](https://crates.io/crates/debugid)
that are compatible with `samply`. Useful for writing your own profiles to be
symbolicated and displayed with `samply load`.
