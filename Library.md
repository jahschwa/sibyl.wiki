### Intro
Sibyl maintains a media "library" of audio and video files and directories to speed up searching. The first time you start Sibyl, it will browse through everything in `audio_dirs` and `video_dirs` to build the library. Sibyl will not be able to find any files added after the library is built. To find new files, simply use the `library rebuild` command.

### Specifying Library Search Paths
The parameters `audio_dirs` and `video_dirs` must be lists. Each entry can either be a local path on the machine running sibyl, or a samba share. In the below example I define the samba shares before the actual library list for easier reading:

```
smb_server_videos = ({'server':'MEDIA',
                      'share':'videos'})

smb_laptop_videos = ({'server':'SCHWALAPTOP',
                      'share':'videos',
                      'username':'schwa',
                      'password':'password'})

VIDEO_DIRS = (['/media/flashdrive/videos',
               smb_server_videos,
               smb_laptop_videos])
```

It shouldn't be a big deal if there are audio files in the folders in `video_dirs` or if there are video files in the folders in `audio_dirs`. I am still exploring exactly how XBMC interacts with different file types. It has distinct playlists for audio and video files, but at some point I might get rid of the audio/video separation in both the library and other sibyl commands.

### The Library File
Sibyl stores the library internally in four variables: `lib_audio_dir`, `lib_audio_file`, `lib_video_dir`, and `lib_video_file`. These are just lists of file paths. It also stores how long the last library rebuild took in `lib_last_elapsed` and the timestamp of the last rebuild in `lib_last_rebuilt`. Additionally, the library is saved in the file specified by `lib_file` (default: `sibyl_lib.pickle`) using python's `pickle` module. The `pickle` module very conveniently saves python variables and objects to a file from which they can later be retrieved and be instantly usable. All previously mentioned variables are stored in a `dict` using `str` keys of the same name before being pickled.

If you want to manually inspect the library, you can do so easily via the python interpreter. For example:

```
import pickle

with open('sibyl_lib.pickle','r') as f:
  lib = pickle.load(f)

lib.keys()
lib['lib_last_rebuilt']
```