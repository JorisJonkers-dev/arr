FROM linuxserver/bazarr:1.6.2@sha256:0cefde35456b7091f6431186d125f70b979584f1761b88e06656384a8e53fada

# No setuid or setgid binary: the estate's pods do not yet forbid privilege escalation.
RUN find / -xdev -perm /6000 -type f -exec chmod ug-s {} +

COPY bazarr-start /usr/local/bin/bazarr-start

# deploy, which owns the media library and these configs already; the image runs read-only as it.
USER 1000:1000
ENTRYPOINT ["/usr/local/bin/bazarr-start"]
CMD []
