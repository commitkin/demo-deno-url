# Deno publish against rust-url #1141

[Commitkin](https://www.commitkin.com) runs downstream tests against library pull requests. This independent historical replay pairs the Deno CLI with [the producer demo](https://github.com/commitkin/demo-rust-url). Neither upstream project is involved in this demo.

[Source snapshot](https://github.com/denoland/deno/tree/15e499e04b45014f510f71b164ebbdacf6063f45) from the parent of [Deno #37250](https://github.com/denoland/deno/pull/37250). Deno is MIT licensed. Source headers and applicable third-party notices are retained. Additional license copies accompany TypeScript 6.0.3 and the AppImage runtime.

Run in consumer/ with the prepared toolchain.

    cargo test --lib tools::publish::unfurl::tests::test_unfurl_types_package -- --exact

The original test, helpers, imports and implementation are unchanged. This is one Rust library test of package and subpath imports during publish. The assertions cover deno.json, package.json and an import map. It does not exercise file drive letters, caches, or a publish to a registry.

To run as a standalone Cargo package, the CLI sources move from cli/ to consumer/. Deno’s local library crates remain at their original paths including cli/lib and cli/snapshot. The CLI manifest inherits the same workspace dependency settings through a single-package workspace with corrected relative paths. The outer workspace excludes consumer/. Cargo pruned the original lockfile offline, retaining the original versions and registry checksums for the selected package, including url 2.5.7 and deno_semver 0.10.1. Only the temporary test copy receives the built url crate. The repository omits unrelated targets, integration fixtures, upstream workflows, submodules and development tooling.

The demo workflow uses Rust 1.100.1 in place of the source tree’s 1.95.0 toolchain, with debug info and incremental builds disabled. It prepares the matching precompiled V8 150.4.0 archive and bindings with SHA-256 checks before offline testing. The stock Commitkin runner verifies the selected artifact and dependencies.
