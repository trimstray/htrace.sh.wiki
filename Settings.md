### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

`htrace.sh` uses simple file (`config`) to configure the parameters and initial settings:

```bash
# Set output colors.
# shellcheck disable=SC2034
#   - on, off
HTRACE_COLORS="on"

# Maximum output line width.
# shellcheck disable=SC2034
#   - <num>, auto
MAX_WIDTH="auto"

# Set path to certificates.
# shellcheck disable=SC2034
#   - /path/to/certs
HTRACE_SSL_PATH="/etc/ssl/certs/"

# Hide source ip addresses from output.
# shellcheck disable=SC2034
#   - on, off
HIDE_SRC_IP="off"

# Set absolute path to cookie file.
# shellcheck disable=SC2034
#   - /path/to/cookie
HTRACE_COOKIE_PATH="/tmp/htrace.sh.cookie"

# DNS server for remote dns requests.
# shellcheck disable=SC2034
#   - <ip-addr>
DNS_SERVER="8.8.8.8"

# Type of zone transfer attack.
# shellcheck disable=SC2034
#   - passive, active, off
ZONE_TRANSFER_TYPE="passive"
```