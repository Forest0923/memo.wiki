## Add new SSH key to github
### System
- Ubuntu 18.04
- git version 2.17.1
- xclip version 0.12

### Generating SSH key
- Set key name as `id_rsa_github`.

```
ssh-keygen -t rsa -b 4096 -C tropicalrainforest23@gmail.com
```

### Adding to ssh-agent

```
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa_github
```

### Adding to GitHub account

```
xclip -sel clip < ~/.ssh/id_rsa.pub
```

> Reference:
>
> [GitHubにSSHで接続する](https://help.github.com/ja/github/authenticating-to-github/connecting-to-github-with-ssh)

