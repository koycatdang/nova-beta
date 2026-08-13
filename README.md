# NOVA beta distribution page

Static page (`index.html`) used to distribute the NOVA Android beta build.

The APK itself is **not** stored in this repo — it's attached to
[GitHub Releases](https://github.com/koycatdang/nova-beta/releases) as an
asset named `latest.apk`. That gives a permanent download link that always
points at the newest build:

```
https://github.com/koycatdang/nova-beta/releases/latest/download/latest.apk
```

For the step-by-step publish workflow (build a new beta → generate
`latest.apk` → cut a GitHub Release), see
`/Users/hoaile/apk/README.md` on the maintainer's machine.
