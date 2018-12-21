### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Docker

The configuration is in the **build/Dockerfile**.

### Build image

```bash
cd htrace.sh/build
docker build --rm -t htrace.sh -f Dockerfile .
```

### Run container

```bash
docker run --rm -it --name htrace.sh htrace.sh -d http://nmap.org -s -h
```