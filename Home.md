### Pre-requisites

- Linux / Windows operating system (Linux is recommended)
  - at the time of writing I'm using Ubuntu 22.04 LTS.
- Docker and docker-compose installed.
- TRaSH Guides folder structure in place (there are commands on the next page), read more [here](https://trash-guides.info/Hardlinks/How-to-setup-for/Docker/#folder-structure), this is what I will use but it can be expanded:

  ```
    storage
    ├── downloads
    │   └──torrents
    │     ├── temp
    │     ├── movies-anime
    │     └── tv-anime
    ├── drop        # I will explain this folder later, it's very useful for Shoko Server.
    │   ├── movies-anime
    │   └── tv-anime
    └── medialibrary
        ├── movies-anime
        └── tv-anime
  ```

- **Optional (_but encouraged_)**:
  - **secret management option**: in my case, I use [**Infisical Cloud**](https://infisical.com/).
  - **backup option**: I suggest [offen/docker-volume-backup](https://offen.github.io/docker-volume-backup/), very powerful and works great.
