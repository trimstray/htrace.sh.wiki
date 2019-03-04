### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Requirements

This tool working with:

- **GNU/Linux** (testing on Debian and CentOS)
- **[Bash](https://www.gnu.org/software/bash/)** (testing on 4.4.19)
- **[Curl](https://curl.haxx.se/)** with specific variables support (≥ 7.52.0)
- **[OpenSSL](https://www.openssl.org/)** (testing on 1.1.0g/h)
- **[jq](https://stedolan.github.io/jq/)** (testing on jq-1.5-1-a5b5cbe)
- **[Mozilla Observatory](https://github.com/mozilla/http-observatory)** (testing on 0.7.1)
- **[Ssllabs](https://github.com/ssllabs/ssllabs-scan)** (testing on v1.5.0)
- **[mixed-content-scan](https://github.com/bramus/mixed-content-scan)** with **php-curl**
- **[testssl.sh](https://testssl.sh/)** (testing on 3.0rc3)
- **[Nmap](https://nmap.org/)** (testing on 7.70)

If you don't know how to install these tools and where they should be placed, please see in **[Dockerfile](https://github.com/trimstray/htrace.sh/blob/master/build/Dockerfile)** where exactly every step is described.

### On MacOS

```bash
brew install coreutils testssl ssllabs-scan jq nmap openssl gnu-getopt gnu-sed node composer

npm install -g observatory-cli

composer global require bramus/mixed-content-scan
```