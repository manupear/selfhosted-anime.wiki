# Getting started

### Table of contents

1. [Getting started](https://github.com/shyonae/selfhosted-anime/wiki/Home)
2. [Building](https://github.com/shyonae/selfhosted-anime/wiki/Building)
3. [Configuration](https://github.com/shyonae/selfhosted-anime/wiki/Configuration)
   1. [Qbittorrent configuration](https://github.com/shyonae/selfhosted-anime/wiki/qBittorrent-configuration)
   2. [Autobrr configuration](https://github.com/shyonae/selfhosted-anime/wiki/Autobrr-config)
   3. [Shoko configuration](https://github.com/shyonae/selfhosted-anime/wiki/Shoko-config)
   4. [Jellyfin configuration](https://github.com/shyonae/selfhosted-anime/wiki/Jellyfin-config)

### Pre-requisites

- Linux operating system
  - at the time of writing I'm using Ubuntu 22.04 LTS.
- Docker and docker-compose installed.
- TRaSH Guides folder structure in place (there are commands on the next page), read more [here](https://trash-guides.info/Hardlinks/How-to-setup-for/Docker/#folder-structure), this is what I will use but it can be expanded:

  ```
    storage
    ├── downloads
    │   └──torrents
    │     ├── movies-anime
    │     └── tv-anime
    ├── drop        # I will explain this folder later, it's very useful for Shoko Server.
    │   ├── movies-anime
    │   └── tv-anime
    └── medialibrary
        ├── movies-anime
        └── tv-anime
  ```

- **Optional (_but encouraged_)**: **secret management option**. In my case, I use [**Infisical Cloud**](https://infisical.com/).
