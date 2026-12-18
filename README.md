# karaokebase-caiomi

Dedicated Karaoke Mugen repository for home-made karaoke. It is the primary
online repository (`Repositories[0]`) served by the self-hosted KM Server at
**kara.caiomi.moe**, so its name matches that hostname and heavy KM apps that
add `kara.caiomi.moe` get this repo. The kara.moe base is loaded on the same
server as a second, local repository.

## Layout

| dir | contents |
|-----|----------|
| `karaokes/` | `<kid>.kara.json` — KaraFileV4 metadata |
| `lyrics/`   | `<kid>.ass` — timed subtitles |
| `tags/`     | `<name>.<tid8>.tag.json` — tags owned by this repo (`repository: kara.caiomi.moe`) |
| `medias/`   | **git-ignored** — media files live only on the KM Server (`repos/caiomi/medias/<kid>.mp4`) and in personal backups; GitHub's 100 MB/file limit rules them out anyway |

Karas here may reference tags from the kara.moe base by TID (both repos are
loaded into one DB).

## Adding a kara

**Through the website.** Sign in on kara.caiomi.moe and use the *Import* form (video,
subtitles, metadata, and new tags if the ones you need do not exist yet). Submissions
are published automatically: the server moves them into this repository, regenerates
its database and pushes the commit here. A tag the kara references that exists neither
in the database nor in the submission is dropped rather than blocking the kara.

**By hand.**

1. Add `karaokes/<kid>.kara.json` and `lyrics/<kid>.ass` (plus any new tag file under
   `tags/`) and push.
2. Put the media as `<kid>.<ext>` in the server's `repos/caiomi/medias/` folder.
3. On the server, run the update script (git pull, database regeneration, previews and
   hardsubs).

The kara.moe base is updated nightly on its own; this repository is updated by the two
mechanisms above.
