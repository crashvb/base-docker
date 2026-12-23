FROM ubuntu:26.04
ARG org_opencontainers_image_created=undefined
ARG org_opencontainers_image_revision=undefined
LABEL \
	org.opencontainers.image.authors="Richard Davis <crashvb@gmail.com>" \
	org.opencontainers.image.base.name="ubuntu:26.04" \
	org.opencontainers.image.created="${org_opencontainers_image_created}" \
	org.opencontainers.image.description="Custom base image with tooling to support derivations." \
	org.opencontainers.image.licenses="Apache-2.0" \
	org.opencontainers.image.source="https://github.com/crashvb/base-docker" \
	org.opencontainers.image.revision="${org_opencontainers_image_revision}" \
	org.opencontainers.image.title="crashvb/base" \
	org.opencontainers.image.url="https://github.com/crashvb/base-docker"

# hadolint ignore=DL3002
USER root

# Reserve UID and GID 1000 for derived images.
RUN if getent passwd ubuntu > /dev/null ; then userdel --remove ubuntu; fi && \
	if getent group ubuntu > /dev/null ; then groupdel ubuntu; fi

# Install packages, download files ...
COPY crashvb-server27nw.sources /tmp/
RUN apt-get update && \
	apt-get install --no-install-recommends --yes \
		ca-certificates && \
	mv /tmp/crashvb-server27nw.sources /etc/apt/sources.list.d/ && \
	apt-get update && \
	apt-get install --no-install-recommends --yes \
		curl \
		docker-apt \
		docker-entrypoint \
		docker-healthcheck \
		gettext-base \
		pwgen \
		vim \
		wget && \
	docker-apt-clean

# Configure: bash profile
RUN sed --in-place --expression="/^HISTSIZE/s/1000/9999/" --expression="/^HISTFILESIZE/s/2000/99999/" /root/.bashrc && \
	printf "set -o vi\n" >> /root/.bashrc && \
	printf "PS1='\${debian_chroot:+(\$debian_chroot)}\\\\t \[\\\\033[0;31m\]\u\[\\\\033[00m\]@\[\\\\033[7m\]\h\[\\\\033[00m\] [\w]\\\\n\$ '\n" >> /root/.bashrc && \
	touch ~/.hushlogin

# Configure: entrypoint, ca-certificates
# hadolint ignore=SC2174
RUN mkdir --mode=0755 --parents /usr/share/ca-certificates/docker/
COPY entrypoint.ca-certificates /etc/entrypoint.d/00ca-certificates

HEALTHCHECK CMD /usr/sbin/healthcheck

ENTRYPOINT ["/usr/sbin/entrypoint"]
CMD ["/bin/bash"]
