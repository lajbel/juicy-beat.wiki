## Metadata

Previously to any charting, tja needs some metadata for parse the song and add it to the song list

**\***: Required

### Main metadata

#### TITLE (*)

The song title, displayed in the Song Selection menu and in the start of the song:

```
TITLE:Turkish March
```

#### SUBTITLE (*)

The song subtitle, displayed in the Song Selection menu and in the start of the song, usually the author:

```
SUBTITLE:--Hiromi Shibano
```

#### GENRE (*)

```
GENRE:Classic Music
```

#### BPM

The song beat per minute, default to `120`.

```
BPM:129
```

## Notes

Every number represents a note.

### Nothing

- `0`: Zero represents there's nothing in that beat.

### Singles

Singles are notes that only needs to be pressed once:

- `1`: left single
- `2`: top single
- `3`: right single