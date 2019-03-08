### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Issues

#### not found in PATH

If you getting this error:

```bash
not found in PATH: <...>
```

You should look here: **[#18](https://github.com/trimstray/htrace.sh/issues/18)**.

#### unable to get local issuer certificate

Set correct environment variable:

```bash
export SSL_CERT_DIR=/path/to/ca/dir
```

#### `HTRACE_COLORS` not working properly

These examples are properly:

```bash
# 1)
export HTRACE_COLORS=off ; htrace.sh -u htrace.sh -u https://nmap.org -s -h

# 2)
sudo HTRACE_COLORS=off htrace.sh -u htrace.sh -u https://nmap.org -s -h
```