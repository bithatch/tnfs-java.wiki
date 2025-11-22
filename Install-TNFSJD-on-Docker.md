This guide is for `tnfsjd`, the server component of TNFS Java. One of the most convenient ways to deploy a server these days is using Docker. This guide explains how.

Every effort is made to provide a working TNFS server out of the box, but you will most likely want to tune things a bit.

# Quick Start

```
docker run bithatch/tnfsjd -p 16384:16384/udp -p 16384:16384/tcp -v /path/to/share:/public-files -v /path/to/config:/configuration
```

# In Depth

Exactly how you configure all parameters for the Docker distribution will depend on your favourite Docker tools, but here are the basics you will always need.

## Volumes

| Path | Description |
| --- | --- |
| /configuration | For your configuration overrides (if any). Empty by default. May contain `tnfsjd/tnfsjd.ini`, `tnfsjd/mounts.ini`, `tnfsjd/authentication.ini` or `tnfsjd/password.properties`. See general documentation for configuration file explanation. |
| /public-files | The default shared space. Is both readable and writable by any anonymous user |

## Ports

| Port | Protocol | Description |
| --- | --- | --- |
| 16384 | UDP | The TNFS file server. |
| 16384 | TCP | The TNFS file server. |

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| TNFS_LOG_LEVEL | INFO | The detail level of log output. May be (from least to most detail) ERROR, WARN, INFO, DEBUG or TRACE |

## User Management

The Docker build uses a simple password file user database that may optionally exist at `/configuration/tnfsjd`. Once you have deploy the server and have it running, attach to a shell in your container and run one of the following.

| Command | Description |
| --- | --- |
| `tnfs-user-add <username>` | Create a new user. You will be prompted for password. |
| `tnfs-user-remove <username>` | Remove an existing user.|
| `tnfs-user-password <username>` | Set the password .|
| `tnfs-user-list` | List all current users.|

*Underneath, the above commands all actually use `tnfs-user` command. If you are not able to run the above commands in your running container, you can instead use `tnfs-user` installed on another computer (e.g. from the SDK) to create a user file and copy it to your container.*

