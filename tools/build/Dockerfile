# The place where Nim is built (tools/pkg.py): an old glibc (2.28), so that the built nim runs on every newer system
# (Rocky/RHEL 8 and 9, Debian 11 and newer, Ubuntu 20.04 and newer). Built on a runner with a newer glibc, nim would not start on those.
FROM rockylinux:8@sha256:bb506c7fb739275cb4af329f8ff21c558af43b4398bf1bb3d93ae417dac92732
# pcre-static is in the PowerTools repository: nimgrep is linked with libpcre.a (tools/pkg.py)
RUN dnf -y --enablerepo=powertools install gcc make git ca-certificates pcre-devel pcre-static && dnf clean all
