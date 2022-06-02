
This should be similar to `nerdctl.lima image list`

```
REPOSITORY    TAG       IMAGE ID        CREATED               PLATFORM       SIZE       BLOB SIZE
busybox       latest    de56395ae078    About a minute ago    linux/amd64    1.3 MiB    758.9 KiB
```

The implementation should use `--format '{{json .}}'`

![images](https://user-images.githubusercontent.com/10364051/171724497-303f0a42-3960-4f2c-8d39-ffa60baa6e47.png)
