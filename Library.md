This plug-in maintains a media "library" of audio and video files and
directories to speed up searching. The first time you start Sibyl, it will
browse through everything in `library.audio_dirs` and `library.video_dirs` to
build the library. Sibyl will not be able to find any files that are created
after the library is built. To find new files, simply use the `library rebuild`
command.

## Dependencies

* [smbc][samba] - (OPTIONAL) python samba bindings - `pip install pysmbc`

## Config

* `library.file` - file in which to store the library (default `data/library.pickle`)
* `library.audio_dirs` - directories to search for audio files (default `[]` i.e. none)
* `library.video_dirs` - directories to search for video files (default `[]` i.e. none)
* `library.max_matches` - max number of search results to return (default `10`; `0` is unlimited)

## Specifying Library Search Paths

The parameters `library.audio_dirs` and `library.video_dirs` are lists of
directories. Each entry can either be a local path on the machine running
sibyl, or a samba share. In the below example the first line is a local folder,
the second is a samba share that does not require a password, and the last is a
samba share that needs a password. Each entry must be separated by a
semi-colon.

```
library.video_dirs = /media/flashdrive/videos;
                     MEDIA,videos;
                     LAPTOP,videos,user,pass
```

It shouldn't be a big deal if there are audio files in the folders in
`library.video_dirs` or if there are video files in the folders in
`library.audio_dirs`. They will likely play without issue. The separation
between types exists due to both the way XBMC interacts with file types (it has
different players and playlists) and for commands that want to distinguish
between the two.

If you have network shares/mounts that aren't available during Sibyl's startup,
they will be ignored during config parsing. If you fix them while Sibyl is
running, you can reload `library.video_dirs` and `library.audio_dirs` with
`sibyl library reload`. If there are new directories, you'll still have to do
`sibyl library rebuild` to index them.

## Unicode Considerations

If you have file names that use characters outside of the ASCII set, you need to
make certain your [locale is set correctly][locale]. Barring that, you can force
it manually by starting Sibyl for example with `LANG=en_US.UTF-8 python run.py`.
You can also check how python is interpreting file names with:

`python -c "import sys; print sys.getfilesystemencoding()"`

If it returns something other than `UTF-8` then you're likely to have a problem.
Both the init script `init/sibyl.init` and the systemd unit `init/sibyl.service`
in this repository already set the locale manually, so if you use either of them
to start sibyl you shouldn't encounter this problem anyway.

## Advanced Info

Sibyl stores the library internally in four variables: `lib_audio_dir`,
`lib_audio_file`, `lib_video_dir`, and `lib_video_file`. These are just lists
of file paths. It also stores how long the last library rebuild took in
`lib_last_elapsed` and the timestamp of the last rebuild in `lib_last_rebuilt`.
Additionally, the library is saved in the file specified by `lib_file`
(default: `data/sibyl_lib.pickle`) using python's `pickle` module. The `pickle`
module very conveniently saves python variables and objects to a file from
which they can later be retrieved and be instantly usable. All previously
mentioned variables are stored in a `dict` using `str` keys of the same name
before being pickled.

If you want to manually inspect the library, you can do so easily via the
python interpreter. For example:

```
import pickle

with open('sibyl_lib.pickle','r') as f:
  lib = pickle.load(f)

lib.keys()
lib['lib_last_rebuilt']
```

## Commands

* [`library`](#library): control media library - library (info|load|rebuild|save)
* [`search`](#search): search all paths for matches - search [include -exclude]

---

### library
`sibyl library (info|load|rebuild|save|reload)`

Sibyl maintains a list of files and folders to speed up searching referred to
as its "library". You can use this function to interact with it. The library is
saved using python's `pickle` module.

 - `info` - Respond with the last time the library was updated
 - `load` - Load the library from the pickle file (default: `sibyl.pickle`)
 - `rebuild` - Traverse all search directories, build the library, then save it
 - `save` - Save the library to a pickle file (default: `sibyl.pickle`)
 - `reload` - Reload the `library.video_dirs` and `library.audio_dirs` config options

---

### search
`sibyl search search1 [search2 search3 ...]`

Same as `audio` but searches both `audio_dirs` and `video_dirs` for matching
files and folders. This command does not interact with XBMC.

 [samba]: https://bitbucket.org/nosklo/pysmbclient/src/057512c24175?at=default
 [locale]: https://wiki.archlinux.org/index.php/locale
