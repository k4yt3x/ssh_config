# K4YT3X's Hardened OpenSSH Client Configuration

A hardened [`ssh_config`](ssh_config) template that favors modern cryptography over compatibility with older servers. It sets defaults for host verification, authentication, and forwarding that you can override per host.

## Versioning

Each release is tagged with the upstream OpenSSH version it targets. For example, if you run OpenSSH 10.6, use the `10.6` tag. The [short URL](https://kt.ax/ssh) tracks `master` instead.

## Deployment

On a new system, replace the default client configuration with the template:

```sh
sudo curl -fL https://raw.githubusercontent.com/k4yt3x/ssh_config/refs/tags/10.6/ssh_config -o /etc/ssh/ssh_config
```

Place host-specific settings before `Host *`; OpenSSH uses the first matching value for most options. To install for one user, create `~/.ssh` with mode `700` and save the template as `~/.ssh/config` with mode `600`.
