# The image ClusterFuzzLite builds the fuzz targets (fuzz/) in: OSS-Fuzz's
# Rust builder, which has nightly and cargo-fuzz, pinned by digest so a new
# image arrives in a pull request that moves the pin (Dependabot's).
FROM gcr.io/oss-fuzz-base/base-builder-rust:v1@sha256:99ce521d18330119973205ac941a46f3aa5a1b13eb41d193127d1a1321e95c84
COPY . $SRC/brnr
WORKDIR $SRC/brnr
COPY .clusterfuzzlite/build.sh $SRC/
