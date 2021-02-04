<!-- TOC -->

- [Add new SSH key to github](#add-new-ssh-key-to-github)
  - [System](#system)
  - [Generating SSH key](#generating-ssh-key)
  - [Adding to ssh-agent](#adding-to-ssh-agent)
  - [Adding to GitHub account](#adding-to-github-account)

<!-- /TOC -->

## Add new SSH key to github

### System

- Ubuntu 18.04
- git version 2.17.1
- xclip version 0.12

### Generating SSH key

- Set key name as `id_rsa_github`.

```sh
ssh-keygen -t rsa -b 4096 -C tropicalrainforest23@gmail.com
```

### Adding to ssh-agent

```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa_github
```

### Adding to GitHub account

```sh
xclip -sel clip < ~/.ssh/id_rsa_github.pub
```

> Reference:
>
> [GitHubにSSHで接続する](https://help.github.com/ja/github/authenticating-to-github/connecting-to-github-with-ssh)
