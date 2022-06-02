
This should be similar to `nerdctl.lima image list`

```
REPOSITORY    TAG       IMAGE ID        CREATED               PLATFORM       SIZE       BLOB SIZE
busybox       latest    de56395ae078    About a minute ago    linux/amd64    1.3 MiB    758.9 KiB
```

The implementation should use `--format '{{json .}}'`