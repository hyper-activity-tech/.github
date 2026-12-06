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
https://cdn.hyperactivity.studio/org/p/hero.png
https://cdn.hyperactivity.studio/org/p/hero-dark.png
https://cdn.hyperactivity.studio/org/s/<repo>.png
https://cdn.hyperactivity.studio/org/r/<repo>/hero.png
https://cdn.hyperactivity.studio/org/r/shared/placeholder.svg
```

`p` = profile, `s` = social, `r` = readme. Paths stay brand-neutral (no
host-specific `/github/` segment). Staging notes live in the private
`hyperactivity` repo under `docs/github/`.

Until those objects are published, Markdown keeps HTML comments (and this
list) so URLs stay stable. Do not invent product screenshots in this repo.

See [Customizing your organization's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).
