### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

### Output colors

Sometimes it is very useful to redirect the output to a file. Default `htrace.sh` produces nonprintable characters (for colors). For disable them export `HTRACE_COLORS` variable:

```bash
export HTRACE_COLORS=off ; htrace.sh -u htrace.sh -u https://nmap.org -s -h
```

or edit `src/settings` configuration file for keep changes persistent.

  > This option does not affect for external tools.