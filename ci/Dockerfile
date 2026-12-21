FROM rust:1.100.1-bookworm@sha256:0a933300da219c824fb1c34a4ffef9a6579eaab7ddbf175c3f8db68ddab345c6
RUN apt-get update && apt-get install -y --no-install-recommends python3 cmake clang libclang-dev lld libdbus-1-dev protobuf-compiler libsqlite3-dev libffi-dev nasm && rm -rf /var/lib/apt/lists/*
ENV CARGO_INCREMENTAL=0 CARGO_BUILD_JOBS=2 CARGO_PROFILE_DEV_DEBUG=0 CARGO_PROFILE_TEST_DEBUG=0
ENV RUSTFLAGS="--cfg tokio_unstable -C link-arg=-fuse-ld=lld"
ENV RUSTY_V8_ARCHIVE=/opt/librusty_v8_simdutf_release_x86_64-unknown-linux-gnu.a.gz
ENV RUSTY_V8_SRC_BINDING_PATH=/opt/src_binding_simdutf_release_x86_64-unknown-linux-gnu.rs
RUN curl -fsSL --retry 3 https://github.com/denoland/rusty_v8/releases/download/v150.4.0/librusty_v8_simdutf_release_x86_64-unknown-linux-gnu.a.gz -o "$RUSTY_V8_ARCHIVE" && echo "f48762ca10d1f1fc605a441c5ae430ec8ce1e9e80f14d78fbc42cb878c30b476  $RUSTY_V8_ARCHIVE" | sha256sum --check
RUN curl -fsSL --retry 3 https://github.com/denoland/rusty_v8/releases/download/v150.4.0/src_binding_simdutf_release_x86_64-unknown-linux-gnu.rs -o "$RUSTY_V8_SRC_BINDING_PATH" && echo "7727826ae479bdb645e807239fb12d1f8e2e23de7a6cf16f5ee592690d1d8506  $RUSTY_V8_SRC_BINDING_PATH" | sha256sum --check
