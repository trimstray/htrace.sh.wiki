### Welcome to the `htrace.sh` wiki! 

You can [file an issue](https://github.com/trimstray/htrace.sh/issues) about it and ask that it be added.

---

## Docker

The configuration is in the [build/Dockerfile](https://github.com/trimstray/htrace.sh/blob/master/build/Dockerfile).

### Build image

```bash
# Go into the repository and build docker image
cd htrace.sh && build/build.sh
```

### Run container

```bash
# Run the app
docker run --rm -it --name htrace.sh htrace.sh -u https://nmap.org -s -h
```