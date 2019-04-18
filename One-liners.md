### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Check redirects

```bash
htrace.sh -u https://example.com
```

## Show basic ssl info and response headers

```bash
htrace.sh -u https://example.com -s -h
```

## Show response body

```bash
htrace.sh -u https://example.com -b
```

## Set POST request method

```bash
htrace.sh -u https://example.com -h -M "POST:'{"username":"xyz","password":"xyz"}'"
                                        ^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                          |                   |
                                         /                     \
                                    POST method         POST method value
```

## Pin a single request to a specified IP address

```bash
htrace.sh -u https://example.com -h --resolve "xxx.xxx.xxx.xxx"
```

## Scan SSL domain configuration

```bash
htrace.sh -u https://example.com --ssllabs --testssl
```

## Show and analyse HTTP response headers

```bash
htrace.sh -u https://example.com -h --observatory
```

## Enumerate subdomains and perform zone transfer

```bash
htrace.sh -u https://example.com --dns
```

## Set credentials to access a URL

```bash
# Standard authentication:
htrace.sh -u https://example.com -h --auth "basic:foo:bar"

# Proxy authentication:
htrace.sh -u https://example.com -h --auth "proxy:foo:bar"

# Cookie authentication:
htrace.sh -u https://example.com -h --auth "cookie:/tmp/example.com.cookie"
```

## Set specific TLS version

```bash
htrace.sh -u https://example.com -s --tlsv 1.1
```