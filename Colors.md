### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

### Output colors

Sometimes it is very useful to redirect the output to a file. Default `htrace.sh` produces nonprintable characters (for colors).

`htrace.sh` use this color scheme:

<p align="center">
    <img src="https://github.com/trimstray/htrace.sh/blob/master/static/img/htrace.sh_colors.png"
        alt="Master">
</p>

For disable them edit `HTRACE_COLORS` variable from `config` configuration file:

```bash
# Set output colors.
# shellcheck disable=SC2034
#   - on, off
HTRACE_COLORS="off"
```

  > This option does not affect for external tools.
