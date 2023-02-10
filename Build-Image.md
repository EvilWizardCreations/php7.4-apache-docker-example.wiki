# No Cache

Build the ***Docker Image*** without using ***cached*** versions of previous image build stages.

```bash
sudo docker build \
    -f php-7-4-apache.Dockerfile \
    --target php-7-4-build \
    --no-cache \
    -t php-7-4-web-server:latest \
    .
```

## Notes

- Using `-f php-7-4-apache.Dockerfile`

    To specify the *filename* to ***build*** otherwise it is expected to be named `Dockerfile`.

- Using `--target php-7-4-build`

    To select the ***build target stage*** from the *Dockerfile*, used mostly in ***Multi Stage*** image builds.
