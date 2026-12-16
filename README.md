# Layerset Rust Musl Cross Build

A Kaptain layerset for a project written in Rust and shipped as a static
binary in an image.

It composes:

| Layer                                                                                   | What it brings                                                                 |
|-----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| [layer-github-flow-strict](https://github.com/kube-kaptain/layer-github-flow-strict)       | Strict GitHub flow quality checks                                              |
| [layer-rust-musl-cross-build](https://github.com/kube-kaptain/layer-rust-musl-cross-build) | The Rust binaries built for amd64 and arm64 ahead of the Docker build          |

It names no kind, so it works for any kind of project that builds its image
from a Dockerfile:

- `docker-build-dockerfile`
- `kubernetes-app-docker-dockerfile`
- `kubernetes-bundle-docker-dockerfile`


## Usage

The project states its own kind. An app with manifests, for example:

```yaml
apiVersion: kaptain.org/1.39
kind: kubernetes-app-docker-dockerfile # Or docker-build-dockerfile or kubernetes-bundle-docker-dockerfile

spec:
  layers:
    - layerset-rust-musl-cross-build:[1.1]
```

See [layer-rust-musl-cross-build](https://github.com/kube-kaptain/layer-rust-musl-cross-build)
for what your project provides and what can be set.
