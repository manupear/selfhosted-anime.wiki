## Folder structure

Create the folders with these commands, in this case the structure will be created _under the home folder of the current user_:

```
mkdir -p ~/storage/downloads/torrents/movies-anime
mkdir -p ~/storage/downloads/torrents/tv-anime
mkdir -p ~/storage/downloads/torrents/temp
mkdir -p ~/storage/drop/movies-anime
mkdir -p ~/storage/drop/tv-anime
mkdir -p ~/storage/medialibrary/movies-anime
mkdir -p ~/storage/medialibrary/tv-anime
```

The folder structure is restricted and varies a bit from the one used in TRaSH Guides, but it uses the same logic.

**Make sure to set the correct [permissions](https://trash-guides.info/Hardlinks/How-to-setup-for/Docker/#permissions).**

```
sudo chown -R $USER:$USER ~/storage
sudo chmod -R a=,a+rX,u+w,g+w ~/storage
```

## Compose section

In the wiki's repo there are two sample files that we'll be using (`.env` and `compose.yml`) to get the containers up and running, they can be further customized based on your needs or integrated in an already existing setup.

- In the compose file, I make use of yaml anchors to avoid repeating code where possible.

### NOTE: For Shoko Server, the `daily` version is UNSTABLE for a reason. You need to update the container AND the web UI daily to have the latest features, and even that might not save you from stuff breaking, so use it at your own risk.

### DISCLAIMER: I wouldn't AUTO-UPDATE the daily version.

### You can use the `latest` tag to get the latest `Stable` version, just note that the menus are going to differ from the ones in the following instructions, also you'll miss some functionalities of the `daily` version.

This will get you started and get your containers up and running, but we have to **configure** them for the magic to work.

You can move to the [Qbittorrent configuration](https://github.com/shyonae/selfhosted-anime/wiki/qBittorrent-configuration).
