# Throw-away IMAP server for integration tests: Debian's own dovecot-imapd, one user, plaintext
# auth, no TLS. Never expose this container to a network. Written for this repo; it does not
# use the dovecot/docker project (CC BY-NC-SA 4.0).
FROM debian:stable-slim@sha256:a64d9dbf633e2a2503afac76be521dc25d9b5765150b30d31a3914d4ae969cab

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends dovecot-imapd \
 && rm -rf /var/lib/apt/lists/* \
 && useradd --system --uid 5000 --home-dir /srv/mail --shell /usr/sbin/nologin vmail \
 && mkdir -p /srv/mail \
 && chown vmail:vmail /srv/mail

COPY dovecot.conf /etc/dovecot/dovecot.conf
# Test credentials for this local container only.
RUN echo 'test@example.test:{PLAIN}test-password' > /etc/dovecot/users

EXPOSE 143
ENTRYPOINT ["/usr/sbin/dovecot", "-F"]
