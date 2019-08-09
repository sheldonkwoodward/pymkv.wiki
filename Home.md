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

## Create and mux a new MKVFile

    mkv = MKVFile()
    mkv.add_track('path/to/track.h264')
    mkv.add_track(MKVTrack('path/to/another/track.aac'))
    mkv.mux('path/to/output.mkv')