# The place where Nim is built (tools/pkg.py): an old glibc (2.28), so that the built nim runs on every newer system
# (RHEL 8 and 9 and their clones, Debian 11 and newer, Ubuntu 20.04 and newer). Built on a runner with a newer glibc, nim would not start on those.
FROM ghcr.io/almalinux/almalinux:8@sha256:e85b75cd6ce05cd1e7616d4b2590077e0acc395e7ee73a9f887b17d1591b6ef3
# The image comes from ghcr.io, not from Docker Hub (which blocked a runner on 2026-12-30).
# pcre-static is in the PowerTools repository: nimgrep is linked with libpcre.a (tools/pkg.py)
RUN dnf -y --enablerepo=powertools install gcc make git ca-certificates pcre-devel pcre-static && dnf clean all
