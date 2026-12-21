FROM linuxserver/bazarr:1.6.3@sha256:eadd15749fabef3d6a8e4c65488bf71ee4df82e16c8bc7a030abedb0078d3fdb

# No setuid or setgid binary: the estate's pods do not yet forbid privilege escalation.
RUN find / -xdev -perm /6000 -type f -exec chmod ug-s {} +

COPY bazarr-start /usr/local/bin/bazarr-start

# deploy, which owns the media library and these configs already; the image runs read-only as it.
USER 1000:1000
ENTRYPOINT ["/usr/local/bin/bazarr-start"]
CMD []
