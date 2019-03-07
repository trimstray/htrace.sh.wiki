### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

In my daily work, I missed a tool with which I could test the configuration of domains in a simple way. The ability to use *curl* or *openssl* is very important, but I did not have the tools to automate this process.

Until now, I used the tools available on the web, but each of them had some shortcomings.

[`htrace.sh`](https://github.com/trimstray/htrace.sh) is a simple shell script to debugging http/https connection tracing, response headers and mixed-content. Scanning domain using Nmap NSE Library.

It also support external security tools: testssl.sh, Mozilla Observatory and SSL Labs API.

<p align="center">
    <img src="https://github.com/trimstray/htrace.sh/blob/master/static/img/htrace.sh_preview.png"
        alt="Master">
</p>

