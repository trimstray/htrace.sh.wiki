### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Reports

If you want to generate a report in html format, use the **[ansi2html.sh](https://raw.githubusercontent.com/pixelb/scripts/master/scripts/ansi2html.sh)** tool.

A detailed description of use:

```bash
htrace.sh -u https://nmap.org -s -h | ansi2html --bg=dark > report.html
```