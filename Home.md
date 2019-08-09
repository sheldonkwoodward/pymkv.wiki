The pymkv module consists of three main classes:
[MKVFile](../wiki/MKVFile), [MKVTrack](../wiki/MKVTrack),
[MKVAttachment](../wiki/MKVAttachment). These three classes can be used
to execute many general operations of mkvmerge. There is also a
[Timestamp](../wiki/Timestamp) class that is used primarily for
splitting MKV files and a [Verifications](../wiki/Verifications) file
that contains functions for verifying different types of MKV related
files.

The mkvmerge documentation can be found
[here](https://mkvtoolnix.download/doc/mkvmerge.html) and the MKVToolNix
download can be found
[here](https://mkvtoolnix.download/downloads.html).

The general process for using pymkv is to create an
[MKVFile](../wiki/MKVFile), add other tracks or files, and then mux it.
Following are examples of what pymkv can do.

# Examples
Below are a few basic examples of how pymkv can be used.

## Create and mux a new MKV
```
mkv = MKVFile()
mkv.add_track('path/to/track.h264')
mkv.add_track(MKVTrack('path/to/another/track.aac'))
mkv.mux('path/to/output.mkv')
```

## Generate a command to mux an MKV
```
mkv = MKVFile()
mkv.add_track('path/to/track.h264')
mkv.add_track(MKVTrack('path/to/another/track.aac'))
mkv.command('path/to/output.mkv')
```

## Import an existing MKV and remove a track
```
mkv = MKVFile('path/to/file.mkv')
mkv.remove_track(0)
mkv.mux('path/to/output.mkv')
```

## Combine the tracks from two MKVs
```
mkv1 = MKVFile('path/to/file1.mkv')
mkv2 = MKVFile('path/to/file2.mkv')
mkv1.add_file(mkv2)
mkv1.mux('path/to/output.mkv')
```