## Initial configuration

Before you set up Shoko Server, let's install Shoko Desktop, you can download it [here](https://shokoanime.com/downloads/). Don't open it for now, we'll configure it later.

- Shoko Desktop is a native Windows application, but there is a way to run it on Linux. Join their [discord](https://discord.com/invite/vpeHDsg) and check this [message](https://discord.com/channels/96234011612958720/96235819366371328/1153877244582821888).
  - The people on the discord are very active and they will help, but be sure to read the pins and search in the support channel if your topic has been asked before.

### NOTE: Shoko Desktop can also run on a different machine, as long as it can connect to Shoko Server, it will work.

Follow the steps on the Shoko website to run the first setup and **STOP** when you arrive at the [Import Folders](https://docs.shokoanime.com/server/setup/).

- For the `Community Sites` I suggest turning off anything related to `The TvDB` and `The Movie DB`. Also, these are the options I use:

[[images/shoko-sites-config.png]]

Now let's create some important folders:

- You will have this kind of folder for both `movies-anime` and `tv-anime`

[[images/shoko-importfolder1.png]]

- Then you will create drop folders for `movies-anime` and `tv-anime`

[[images/shoko-dropfolder1.png]]

In the end, it will look like this:

[[images/shoko-foldersconfigured.png]]

- Now, why did we have to create these drop folders? Well, you want them as a place to put the hardlinks from the torrent client. You want an intermediate folder because watching your entire anime folder for changes is really resource heavy and there are also [kernel limits](https://stackoverflow.com/questions/23035042/can-inotify-handle-a-large-amount-of-directories) (RAM / I/O)

### NOTE: If you changed the folders' `Name`, write them somewhere as we'll use them in a bit.

---

## Internal Shoko Server config

Now that you have Shoko opened, head into the `Settings` and change the `Other Options > Update Channel` to `Unstable` and then click on the button above close to the `WebUI Version` that says `Update available.`

[[images/shoko-unstable.png]]

- **CLOSE** the page, open a new one and connect to the server again, you should now have the new UI.

### NOTE: It is UNSTABLE for a reason. You need to update the container AND the web UI daily to have the latest features, and even that might not save you from stuff breaking, so use it at your own risk.

### DISCLAIMER: I wouldn't AUTO-UPDATE the daily version.

### You can use the Stable version, just note that the menus are going to differ from the ones in the following instructions.

Go to the top right and click the gear icon to go into the `Options`, then go to the `Import` section and tick everything there so everything is enabled.

[[images/shoko-importoptions.png]]

Under the `AniDB` submenu, put the `UDP API Key` found [here](https://anidb.net/user/setting) (under `Account`) in the `AVDump Key` slot on Shoko, you will use this key to do AVDumps of unrecognized files. There's more info on the discord and on AniDB itself, **I would advise you read it before doing anything with unrecognized files.**

Before moving to Shoko Desktop, you need to install the [LuaRenamer](https://github.com/Mik1ll/LuaRenamer) plugin. Just follow the **installation steps** on the page.

### Make sure this plugin is present otherwise your files won't get renamed and moved to the right directories.

---

## Shoko Desktop configuration

Once you open the application, you will need to connect to your Shoko Server instance.

Go to the `Utilities` tab, then on the left go to `File Renaming`.

In the script section, put the following code (provided by the lovely people on the Shoko Discord server):

```
remove_illegal_chars = false
replace_illegal_chars = true

local maxnamelen = 35
local animelanguage = Language.English
local episodelanguage = Language.English
local spacechar = " "

local group = ""
if (file.anidb and file.anidb.releasegroup) then
  group = "[" .. (file.anidb.releasegroup.shortname or file.anidb.releasegroup.name) .. "]"
end
local animename = anime:getname(animelanguage) or anime.preferredname

-- CUSTOM CONDITION HERE --
if anime.type == AnimeType.Movie then
    destination = "Anime Movies" -- MODIFY ACCORDING TO DESTINATION FOLDER
else
    destination = "Anime Shows" -- MODIFY ACCORDING TO DESTINATION FOLDER
end

local episodename = ""
local engepname = episode:getname(Language.English) or ""
local episodenumber = ""
-- If the episode is not a complete movie then add an episode number
if anime.type ~= AnimeType.Movie or not engepname:find("^Complete Movie") then
  local fileversion = ""
  if (file.anidb and file.anidb.version > 1) then
    fileversion = "v" .. file.anidb.version
  end
  -- Padding is determined from the number of episodes of the same type in the anime (#tostring() gives the number of digits required, e.g. 10 eps -> 2 digits)
  -- Padding is at least 2 digits
  local epnumpadding = math.max(#tostring(anime.episodecounts[episode.type]), 2)
  episodenumber = episode_numbers(epnumpadding) .. fileversion

  -- If this file is associated with a single episode and the episode doesn't have a generic name, then add the episode name
  if #episodes == 1 and not engepname:find("^Episode") and not engepname:find("^OVA") then
    episodename = episode:getname(episodelanguage) or ""
  end
end

local res = file.media.video.res or ""
local codec = file.media.video.codec or ""
local bitdepth = ""
if (file.media.video.bitdepth and file.media.video.bitdepth ~= 8) then
  bitdepth = file.media.video.bitdepth .. "bit"
end

local dublangs = from(file.media.audio):select("language"):distinct()
local sublangs = from(file.media.sublanguages):distinct()
local source = ""
local centag = ""
if (file.anidb) then
  source = file.anidb.source
  -- Censorship is only relevent if the anime is age restricted
  if (anime.restricted) then
    if (file.anidb.censored) then
      centag = "[CEN]"
    else
      centag = "[UNCEN]"
    end
  end
  -- Dub and sub languages from anidb are usually more accurate
  -- But will return a single unknown language if there is none, needs to be fixed in Shoko
  dublangs = from(file.anidb.media.dublanguages):distinct()
  sublangs = from(file.anidb.media.sublanguages):distinct()
end

local langtag = ""
local nonnativedublangs = dublangs:except({ Language.Japanese, Language.Chinese, Language.Korean, Language.Unknown })
if (nonnativedublangs:count() == 1 and dublangs:count() == 2) then
  langtag = "[DUAL-AUDIO]"
elseif (dublangs:count() > 2) then
  langtag = "[MULTI-AUDIO]"
elseif (nonnativedublangs:count() > 0) then
  langtag = "[DUB]"
end


local crchash = ""
-- CRC can be null if disabled in Shoko settings, so need to check it
if (file.hashes.crc) then
  crchash = "[" .. file.hashes.crc .. "]"
end

local fileinfo = "(" .. table.concat({ res, codec, bitdepth, source }, " "):cleanspaces(spacechar) .. ")"

local namelist = {
  group,
  animename:truncate(maxnamelen),
  episodenumber,
  episodename:truncate(maxnamelen),
  fileinfo,
  langtag,
  centag,
  crchash,
}

filename = table.concat(namelist, " "):cleanspaces(spacechar)
subfolder = { animename }
```

- This is where the name you've modified before matters, modify the `-- CUSTOM CONDITION HERE --` with the relevant names, same as the ones in Shoko.

Click on `Run this script when importing files into collection`, make sure you've selected `LuaRenamer` from the drop-down menu and **DONT'T FORGET** to click `Save`. It should look like this:

[[images/shoko-desktop.png]]

And you should be set! Only Jellyfin is missing, at this point you could already try to download an anime and test if everything works thus far (with Autobrr too if you're lucky to catch a release).

- **Don't forget to [check](https://trash-guides.info/Hardlinks/Check-if-hardlinks-are-working/) if hardlinks are working.**
