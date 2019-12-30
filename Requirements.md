### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Requirements

This tool working with:

- **GNU/Linux** (testing on Debian 8/9, Ubuntu 18.x, CentOS 7) and **MacOS**
- **[Bash](https://www.gnu.org/software/bash/)** (testing on 4.3.30(1)-release, 4.3.48(1)-release)
- **[Curl](https://curl.haxx.se/)** with specific variables support (≥ 7.52.0)
- **[OpenSSL](https://www.openssl.org/)** (testing on 1.0.2g, 1.1.0g/h/j, 1.1.1a/b/c/d, 1.0.2-chacha)
- **[jq](https://stedolan.github.io/jq/)** (testing on jq-1.5-1-a5b5cbe)
- **[mmdblookup](https://maxmind.github.io/libmaxminddb/mmdblookup.html)** (testing on 1.0.4/1.2.0)
- **[testssl.sh](https://testssl.sh/)** (testing on 3.0rc3)
- **[Mozilla Observatory](https://github.com/mozilla/http-observatory)** (testing on 0.7.1)
- **[Ssllabs](https://github.com/ssllabs/ssllabs-scan)** (testing on v1.5.0)
- **[mixed-content-scan](https://github.com/bramus/mixed-content-scan)** (testing on 2.8/2.9 with php-curl)
- **[Nmap](https://nmap.org/)** + **[NSE](https://nmap.org/book/nse.html)** + **[Vulscan](https://github.com/scipag/vulscan)** (testing on 7.70)
- **[wafw00f](https://github.com/EnableSecurity/wafw00f)**
- **[SubFinder](https://github.com/subfinder/subfinder)**
- **[Nghttp2](https://nghttp2.org/)**

If you don't know how to install these tools and where they should be placed, please see:

- **[Dockerfile](https://github.com/trimstray/htrace.sh/blob/master/build/Dockerfile)** - Alpine Linux
- **[dependencies.sh](https://github.com/trimstray/htrace.sh/blob/master/dependencies.sh)** - at this moment only Debian/Ubuntu, CentOS 7 and MacOS support
