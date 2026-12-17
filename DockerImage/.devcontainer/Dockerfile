FROM debian:bookworm-slim

ARG DEBIAN_FRONTEND=noninteractive

# Allow manual pages before installing or reinstalling packages.
RUN printf 'path-include=/usr/share/man/*\npath-include=/usr/share/groff/*\n' \
    > /etc/dpkg/dpkg.cfg.d/zz-lab-manpages

RUN apt-get update \
    && apt-get install -y --reinstall --no-install-recommends \
      build-essential gdb valgrind clang-format cmake pkg-config \
      bash bash-completion tcsh ksh shellcheck \
      git curl wget ca-certificates openssh-client unzip zip python3 \
      man-db manpages manpages-dev groff-base less vim nano \
      procps psmisc strace lsof file binutils iproute2 net-tools netcat-openbsd \
      gawk sed grep diffutils findutils coreutils util-linux locales sudo \
    && mandb -q \
    && man -w grep \
    && man -w chmod \
    && rm -rf /var/lib/apt/lists/* \
    && sed -i '/en_US.UTF-8/s/^# //g' /etc/locale.gen \
    && locale-gen \
    && useradd --create-home --shell /bin/bash --uid 1000 vscode \
    && printf 'vscode ALL=(root) NOPASSWD:ALL\n' > /etc/sudoers.d/vscode \
    && chmod 0440 /etc/sudoers.d/vscode

ENV LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8

USER vscode
WORKDIR /workspace
CMD ["/bin/bash"]
