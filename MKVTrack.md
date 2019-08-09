The MKVTrack class represents a track to be used while muxing an MKV.
MKVTracks represent a standalone track file, such as *.h264* or *.aac*
files, or they represent one track within an MKV. pymkv attempts to
isolate the track information from other parts of its MKV, this allows
them to be used as if they are standalone tracks.

# Constructor

**pymkv.MKVTrack** (file_path, track_id=0, track_name=None,
language=None, default_track=False, forced_track=False)

  - file_path (str)  
    See *file_path* property. This is the only required argument.

  - track_id (int, optional)  
    See *track_id* property.

  - track_name (str, optional)  
    The name that will be given to the track when muxed into a file.

  - language (str, optional)  
    See *language* property.

  - default_track (bool, optional)  
    See *default_track* property.

  - forced_track (bool, optional)  
    See *forced_track* property.

# Properties

  - mkvmerge_path (str)  
    Path to mkvmerge. Should be set if mkvmerge is not in $PATH.

  - file_path (str)  
    Path to the track file. This can also be an MKV where the
    *track_id* is the track represented in the MKV. Setting this
    property will reset *track_id* to 0.

  - track_id (int)  
    The id of the track to be used in the file. Does not need to be set
    unless the input file has multiple tracks.

  - language (str)  
    The language of the track. It must be an ISO639-2 language code.

  - tags (str)  
    Path to a tags file to be added to the track.

  - track_codec (str)  
    Reads the track codec. **Cannot be set.**

  - track_type (str)  
    Reads the track type. **Cannot be set.**

  - default_track (bool)  
    Determines if the track should be the default track of its type when
    muxed into an MKV file.

  - forced_track (bool)  
    Determines if the track should be a forced track when muxed into an
    MKV file.

  - no_chapters (bool)  
    Determines if built-in chapters should be included when muxed.

  - no_global_tags (bool)  
    Determines if built-in global tags should be included when muxed.

  - no_track_tags (bool)  
    Determines if built-in track tags should be included when muxed.

  - no_attachments (bool)  
    Determines if built-in attachments should be included when muxed.

# Examples

## New track from track file
```
track = MKVTrack('path/to/track.h264')  # create track from file
track.track_name = 'Some Name'  # set track name
track.language = 'eng'  # set track language
```
## New track from MKV
```
track = MKVTrack('path/to/MKV.mkv', track_id=1)  # represents track 1 from the MKV
track.no_global_tags = True  # exclude global tags existing in the MKV from the new track
```