# ArtCraft Web Images

This repository builds public, reproducible container images for the official ArtCraft web release assets. The workflow downloads the upstream release, verifies its published SHA-256 digest, and serves the static files through the unprivileged NGINX base image.
