# public-fileserver

Public hosting for the `fileserver` binary used by the openprose sprite-pool.

Binaries are attached as assets to tagged releases. The sprite-pool bootstrap
downloads the Linux amd64 build from:

```
https://github.com/openprose/public-fileserver/releases/download/v1/fileserver-linux-amd64
```

This repo exists to remove the dependency on a private S3 bucket for a
publicly-accessible binary. Source for the fileserver lives elsewhere.
