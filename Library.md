This plug-in maintains a media "library" of audio and video files and
directories to speed up searching. The first time you start Sibyl, it will
browse through everything in `audio_dirs` and `video_dirs` to build the
library. Sibyl will not be able to find any files that are created after the
library is built. To find new files, simply use the `library rebuild` command.

## Commands

* `library`: control media library - library (info|load|rebuild|save)

### library
`sibyl library [info|load|rebuild|save]`

Sibyl maintains a list of files and folders to speed up searching referred to
as its "library". You can use this function to interact with it. The library is
saved using python's `pickle` module.

 - `info` - Respond with the last time the library was updated
 - `load` - Reload the library from the pickle file (default: `sibyl.pickle`)
 - `rebuild` - Traverse all search directories, build the library, then save it
 - `save` - Save the library to a pickle file (default: `sibyl.pickle`)

## Specifying Library Search Paths

The parameters `audio_dirs` and `video_dirs` are lists of directories. Each
entry can either be a local path on the machine running sibyl, or a samba
share. In the below example the first line is a local folder, the second is a
samba share that does not require a password, and the last is a samba share
that needs a password. Each entry must be separated by a semi-colon.

```
VIDEO_DIRS = /media/flashdrive/videos;
             MEDIA,videos;
             LAPTOP,videos,user,pass
```

It shouldn't be a big deal if there are audio files in the folders in
`video_dirs` or if there are video files in the folders in `audio_dirs`. They
will likely play without issue. The separation between types exists due to both
the way XBMC interacts with file types (it has different players and playlists)
and for commands that want to distinguish between the two.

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
