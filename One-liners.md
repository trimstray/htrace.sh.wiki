### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

# Table of Contents

- [Check redirects](#check-redirects)
- [Show basic SSL configuration and response headers](#show-basic-ssl-configuration-and-response-headers)
- [Show basic SSL configuration and enable SSL debug mode](#show-basic-ssl-configuration-and-enable-ssl-debug-mode)
- [Show response body](#show-response-body)
- [Set POST request method](#set-post-request-method)
- [Pin a single request to a specified IP address](#pin-a-single-request-to-a-specified-ip-address)
- [Scan SSL domain configuration](#scan-ssl-domain-configuration)
- [Show and analyse HTTP response headers](#show-and-analyse-http-response-headers)
- [Send request headers](#send-request-headers)
- [Enumerate subdomains and perform zone transfer](#enumerate-subdomains-and-perform-zone-transfer)
- [Set credentials to access a URL](#set-credentials-to-access-a-url)
- [Set specific HTTP version](#set-specific-http-version)
- [Set specific TLS version and Ciphersuite](#set-specific-tls-version-and-ciphersuite)
- [Set path to the OpenSSL binary](#set-path-to-the-openssl-binary)

## Check redirects

```bash
htrace.sh -u https://example.com
```

## Show basic SSL configuration and response headers

```bash
htrace.sh -u https://example.com -s -h
```

## Show basic SSL configuration and enable SSL debug mode

```bash
htrace.sh -u https://example.com -s --ssl-debug
```

## Show response body

```bash
htrace.sh -u https://example.com -b
```

## Set POST request method

```bash
htrace.sh -u https://example.com -h -M "POST:'{"username":"xyz","password":"xyz"}'"
                                        ^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                         /                    \
                                        /                      \
                                   POST method          POST method value
```

## Pin a single request to a specified IP address

```bash
htrace.sh -u https://example.com -h --resolve "xxx.xxx.xxx.xxx"
htrace.sh -u https://example.com -h --resolve "xxx.xxx.xxx.xxx:443"
```

## Scan SSL domain configuration

```bash
htrace.sh -u https://example.com --ssllabs --testssl
```

## Show and analyse HTTP response headers

```bash
htrace.sh -u https://example.com -h --observatory
```

## Send request headers

```bash
# One request header
htrace.sh -u https://example.com -h -H 'Host: example.com'
# Multiple request headers
htrace.sh -u https://example.com -h -H 'Host: example.com ; x-debug-mode: true'
```

## Enumerate subdomains and perform zone transfer

```bash
htrace.sh -u https://example.com --dns
```

## Set credentials to access a URL

```bash
# Standard authentication
htrace.sh -u https://example.com -h --auth "basic:foo:bar"

# Proxy authentication
htrace.sh -u https://example.com -h --auth "proxy:foo:bar"

# Cookie authentication
htrace.sh -u https://example.com -h --auth "cookie:/tmp/example.com.cookie"
```

## Set specific HTTP version

```bash
htrace.sh -u https://example.com --httpv 1.1
```

## Set specific TLS version and Ciphersuite

```bash
htrace.sh -u https://example.com -s --tlsv 1.1 --ciph "TLS_DHE_RSA_WITH_AES_256_CBC_SHA"
```

## Set path to the OpenSSL binary

```bash
htrace.sh -u https://example.com -s --openssl /usr/bin/openssl-v1.1.1b
```
