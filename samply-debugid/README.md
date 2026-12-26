Stackpulse fork of [mstange/samply](https://github.com/mstange/samply) at `1920bd32c569de5650d1129eb035f43bd28ace27`.
This release includes [a backport](https://github.com/pablogsal/wholesym/commit/b201c693ac5b6f7f4e13e44579e77441a1d916cc). The API names are unchanged. The registry names use the `-stackpulse` suffix.
See [fork maintenance](https://github.com/pablogsal/wholesym/blob/main/FORK.md).

---

# samply-debugid

This crate allows generating [`debugid`s](https://crates.io/crates/debugid)
that are compatible with `samply`. Useful for writing your own profiles to be
symbolicated and displayed with `samply load`.
