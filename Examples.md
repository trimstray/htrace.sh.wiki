### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Check redirects

```bash
htrace.sh -u https://example.com
```

## POST method

```bash
htrace.sh -u https://example.com -h -M "POST:aaa bbb ccc"
                                        ^^^^ ^^^^^^^^^^^
                                          |       |
                                         /         \
                                    POST method  POST method
                                                    value
```