### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

### Output colors

Sometimes it is very useful to redirect the output to a file. Default `htrace.sh` produces nonprintable characters (for colors).

For disable them edit `HTRACE_COLORS` variable from `config` configuration file:

```bash
# Set output colors.
# shellcheck disable=SC2034
#   - on, off
HTRACE_COLORS="off"
```

  > This option does not affect for external tools.

I recommend to use [deep](https://github.com/mbadolato/iTerm2-Color-Schemes#deep) color scheme of your terminal.