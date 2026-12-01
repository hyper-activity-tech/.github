# HyperActivity on GitHub

This public repository holds GitHub organization defaults for
[HyperActivity](https://github.com/hyper-activity-tech).

| Path | Purpose |
| --- | --- |
| [`profile/README.md`](profile/README.md) | Public organization Overview |
| [`SECURITY.md`](SECURITY.md) | Default vulnerability reporting |
| [`SUPPORT.md`](SUPPORT.md) | Default support contacts |

The company website is [hyperactivity.studio](https://hyperactivity.studio).
The website source lives in a private repository.

## Org / GitHub chrome media (CDN)

Brand and org chrome objects are reserved on the brand/site CDN host (not the
hashed `/_nuxt` shared CDN):

```text
https://cdn.hyperactivity.studio/org/github/profile/hero.png
https://cdn.hyperactivity.studio/org/github/profile/hero-dark.png
https://cdn.hyperactivity.studio/org/github/social/<repo>.png
https://cdn.hyperactivity.studio/org/github/readme/<repo>/hero.png
https://cdn.hyperactivity.studio/org/github/readme/shared/placeholder.svg
```

Until those objects are published, Markdown keeps HTML comments (and this
list) so URLs stay stable. Do not invent product screenshots in this repo.

See [Customizing your organization's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).
