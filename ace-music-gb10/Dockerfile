# syntax=docker/dockerfile:1
# ACE Music v1 Flash v0.1.2. The CLI embeds the matching Python sources.
FROM rust:1.99-bookworm@sha256:e566673f94ee3013baae79d08125b5ca1e66e9be2db8d4e07f2e4f81b5b99807 AS cli
ADD --checksum=sha256:1c5b5ef6955254894fed1614954ddd40b31c5fe4216493a92b71f12b8220d44b \
    https://codeload.github.com/ACE-Music/ACE-Music-V1-Flash/tar.gz/d51f48d9be1702b4ce6c01e91276eb4918281b09 /src.tar.gz
WORKDIR /ace
RUN tar -xzf /src.tar.gz --strip-components=1 && \
    CARGO_TARGET_DIR=/build cargo build --release --locked -j 4

FROM python:3.13-slim-bookworm@sha256:1fe519ebd04989f9d6927bfa447fb0767110a1f5934c9fc95d6cfafbfc358c90
# Keep the compiler for CUDA kernel JIT. No models or local build context.
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential ca-certificates curl libgomp1 libibverbs1 libnuma1 libsndfile1 socat && \
    rm -rf /var/lib/apt/lists/* && pip install --no-cache-dir uv==0.13.15
WORKDIR /ace
COPY --from=cli /ace/ ./
RUN uv sync --locked --no-cache --python /usr/local/bin/python3.13 --extra pytorch --extra vllm --no-dev
COPY --from=cli /build/release/acemusic /usr/local/bin/acemusic
ENV PATH=/ace/.venv/bin:$PATH ACEMUSIC_PYTHON=/ace/.venv/bin/python
USER 1000:1000
ENTRYPOINT ["acemusic"]
