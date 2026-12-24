# 开野远程 · 界面线稿

OpenFieldRemote interface wireframes: every screen of the clients, numbered by platform (M for macOS, A for Android, W for the web, S for the server admin). Each screen has an anchor, for example `#a07`.

- View online: <https://openfieldremote.com/wireframes/>
- Edit `index.html` here. It is the only copy; the main repository links to it.

## Publish

The page is served by the website (`OpenFieldRemote/website`). With both repositories cloned side by side in one folder:

```sh
cd ../website
make deploy   # copies ../wireframes/index.html into the site and uploads it
```

The old address `lewangdev.github.io/openfield-wireframes` redirects to the online copy.
