# LeRobot Datasets in the Watchdog

## Summary

This RFC lets the Watchdog of the Python SDK ingest LeRobot datasets, as it
already does for MCAP files and ROS bags. Today the Watchdog only looks at
files, while a LeRobot dataset is a folder, so a dataset copied into a
watched folder is never ingested ([#1291][issue]).

The Watchdog recognizes a dataset by the layout of its folder, and treats the
folder as a whole: the files inside it are never ingested on their own. It
ingests the dataset with the existing `LeRobotInjector`, which already creates
one sequence per episode.

Three parts of the design differ from today:

- **One status file for every type.** `.dataset_status.toml` replaces
  `.already_loaded.txt` and `.quarantine_file.txt`. It records the state of
  each file and each episode, grouped by dataset, with the status of each
  dataset.
- **A LeRobot dataset is ingested only when it is complete.** While LeRobot
  records a dataset, its Parquet files cannot be read, and a recording
  pauses for 60 seconds between two episodes by default. So the age of the
  files is not enough: the Watchdog also checks that the Parquet files of
  the dataset have their footer.
- **The Watchdog records each episode, not each dataset.** An episode that
  fails is retried or quarantined on its own, without ingesting the others
  again. When a recording is resumed, the new episodes have no entry yet,
  so they are ingested once the dataset is complete again.

The scan also changes for every type: it walks the folder with `os.walk`,
always ignores hidden files and folders, and never enters a dataset
folder. The `LeRobotInjector` gets an option to ingest only some episodes
of a dataset. The Watchdog gets no new option.

## Glossary

- **Watchdog**: the module of the Python SDK (`mosaicolabs.watchdog`) that
  watches a folder and ingests the new files it finds, either once
  (`single-pass`) or until it is stopped (`daemon`).
- **Scan**: one pass of the Watchdog over the watched folder, to find what
  is new. In `daemon` mode a scan starts every few seconds.
- **State files**: the two text files that the Watchdog uses today,
  `.already_loaded.txt` and `.quarantine_file.txt`, with one path per line.
  They record what the Watchdog has ingested and what failed, so that
  nothing is ingested twice. This RFC replaces them with the status file.
- **Status file**: `.dataset_status.toml`, the file that replaces the state
  files (see [The status file](#the-status-file)).
- **Dataset**: in the status file, a group of files or episodes: a LeRobot
  dataset, or the folder that directly holds some MCAP files and ROS bags.
- **Entry**: the state of one file or one episode in the status file.
- **Quarantine**: where the Watchdog puts what failed to be ingested, so
  that it is not tried again at every scan.
- **Hidden**: a file or folder whose name starts with `.`.
- **LeRobot dataset**: a folder in the format of the
  [LeRobot][lerobot] library, version 3.0, with `meta/info.json`,
  `meta/episodes/` and `data/`. The SDK reads only this version.
- **Episode**: one recording of a task inside a LeRobot dataset, for
  example one attempt of a robot to pick an object. A dataset holds many
  episodes, numbered from 0. The LeRobot Bridge ingests each episode as its
  own sequence, named `<prefix>_episode_<index>`.
- **Parquet footer**: the end of a Parquet file, which describes its
  content. A Parquet file cannot be read without it, and a writer adds it
  only when it closes the file.
- **Finalize**: the last step of a LeRobot recording, which closes the open
  files and writes their footers.
- **Resume**: recording new episodes into an existing LeRobot dataset.

## Motivation

The Watchdog lets a team ingest its recordings without running an
injector by hand for each one: a robot or a workstation copies its
recordings into a folder, and the Watchdog ingests them. Today this works
for MCAP files and ROS bags, but not for LeRobot datasets, although the SDK
already has a LeRobot Bridge to ingest them.

The Watchdog lists only files with a supported extension (`.mcap`, `.bag`,
`.db3`). A LeRobot dataset is a folder of Parquet, JSON and, often, MP4
files, so the Watchdog ignores it. A team recording with LeRobot has to run
`mosaicolabs.lerobot_injector` by hand for each dataset, and again each
time it records new episodes into an existing one.

Supporting datasets is not only a matter of adding an extension, because a
dataset differs from a file in three ways:

- **It is written over a long time.** A recording with `lerobot-record`
  has 50 episodes by default, with 60 seconds between two episodes to reset
  the scene, when nothing is written. During the whole recording, the open
  Parquet files have no footer, so they cannot be read.
- **It is many sequences.** A failure usually concerns one episode, not the
  whole dataset.
- **It can grow.** A recording can be resumed later, to add episodes to the
  same dataset.

The state files cannot describe this: they hold one path per line, with no
way to group the episodes of a dataset or to say that a dataset is waiting
for its recording to end.

## Design

The changes are all in the Python SDK: the Watchdog
(`mosaicolabs.watchdog`), the LeRobot Bridge
(`mosaicolabs.bridges.lerobot`) and the LeRobot injection commands.
`mosaicod`, the protocol and the ontologies do not change.

### The status file

`.dataset_status.toml`, in the watched folder, replaces
`.already_loaded.txt` and `.quarantine_file.txt` for every type. For
example:

```toml
["."]
status = "COMPLETED"
"drive.mcap" = "LOADED"

[run_01]
status = "PARTIAL"
"drive.mcap" = "LOADED"
"lidar.bag" = "QUARANTINED"
"cam_0.db3" = "IN_QUEUE"

["run_01/pusht"]
status = "PARTIAL"
episode_000000 = "LOADED"
episode_000001 = "LOADED"
episode_000002 = "QUARANTINED"

["run_02/stack"]
status = "WAITING"
```

#### Datasets

- Each table is a dataset, named by its path relative to the watched
  folder, with `/`.
- A LeRobot dataset is its folder, at any depth. The watched folder itself
  is never a LeRobot dataset: if it has the layout of one, the Watchdog logs
  a warning at start, since the dataset is not ingested.
- For MCAP files and ROS bags, the dataset is the folder that directly
  holds the file. The files at the root of the watched folder belong to the
  dataset `"."`, the watched folder itself. It is always present in the
  file, even with no entries. No subfolder can have this name. The files
  of a folder are still ingested one by one, each once it is older than
  `min_file_age_s`, even if other files of the same folder are still being
  written.
- A table holds the `status` of the dataset and one entry per file or
  episode. They cannot clash: an entry key always has a file extension or
  the `episode_` prefix.
- The type of a dataset is not stored. The Watchdog finds it from the
  folder at every scan, and for files it still chooses the injector per
  file, as today.

#### Entries

- The key of an entry is the file name for a file, and `episode_` followed
  by the index with 6 digits for an episode, as in the sequence name.
- An entry is `IN_QUEUE`, `LOADED` or `QUARANTINED`.
- A file or episode whose key is not in the table of its dataset is new. A
  file younger than `min_file_age_s` gets no entry, as today.

#### Dataset status

- `COMPLETED`: every entry is `LOADED`. For a LeRobot dataset, the dataset
  must also be complete (see
  [When a LeRobot dataset is complete](#when-a-lerobot-dataset-is-complete)),
  and every episode listed in `meta/episodes/` must have an entry. A table
  with no entries, such as an empty `"."`, is `COMPLETED`.
- `PARTIAL`: some entry is `IN_QUEUE` or `QUARANTINED`, or, for a LeRobot
  dataset, some episode listed in `meta/episodes/` has no entry yet.
- `WAITING`: LeRobot only. The dataset is not complete: a recording is
  running, or it crashed and will never complete.
- `INVALID`: LeRobot only. The dataset cannot be opened at all: its
  version is not 3.0, or its `meta/info.json` is invalid while older than
  `min_file_age_s`.
- `WAITING` and `INVALID` take precedence over `COMPLETED` and `PARTIAL`.
- The status is written for people. The Watchdog never reads it back: it
  computes it again at every scan, from the dataset folder and the entries,
  and rewrites the file only when a status changes. A manual edit of
  `status` is overwritten.
- A dataset that is no longer on disk keeps its table and its last status.

#### Format

- The file is written with `tomli_w` and read with `tomllib`. `tomli_w`
  quotes a name only when TOML needs it, as in the example, and escapes any
  character, so every file and folder name can be recorded. `tomli_w` is
  already a dependency of the SDK.
- Every top-level value must be a table. In a table, `status` must be one
  of the 4 statuses, and every other value one of the 3 entry states.
  Anything else makes the file invalid. A table without `status` is valid,
  since the Watchdog computes the status again at every scan.

#### Reading and writing

- Every change reads the file again, applies the change, writes a
  temporary file in the same folder and renames it with `os.replace`, under
  the lock of the store. The file is never half written.
- At start, as today, an unreadable or invalid file stops the Watchdog.
  During a run, the file is read again at every scan, so manual edits take
  effect. If it is invalid, the Watchdog stops with an error and does not
  overwrite it.
- At start, every `IN_QUEUE` entry is removed, since its run was
  interrupted, so the file or episode is new again.
- To retry an entry by hand, delete its line. Deleting a `LOADED` entry
  makes the Watchdog ingest it again, which fails with `already exists`.

#### No migration

- `.already_loaded.txt` and `.quarantine_file.txt` are no longer read. If
  one of them is found at start, the Watchdog logs a warning that it is
  ignored.
- After the upgrade, the files listed there are tried again. Their
  sequences already exist, so they fail and are quarantined.
- Users read and edit these files, so this is a breaking change (see
  [Drawbacks](#drawbacks)).

### Which files and folders a scan sees

- Hidden files and folders are always ignored, for every type. This
  changes the behavior for MCAP files and ROS bags. It also ignores the
  hidden temporary folder, `.<name>.*`, where the LeRobot Bridge writes an
  exported dataset before renaming it.
- The scan walks the folder with `os.walk(topdown=True)`. It removes the
  hidden folders and the dataset folders from `dirnames`, so that it never
  enters them: the files of a dataset are never candidates on their own,
  and a dataset inside another dataset is ignored. Today's `rglob` cannot
  skip a folder. `Path.walk` is not used, since it exists only from
  Python 3.12, and the SDK still runs on Python 3.11.
- `glob_pattern` is matched with
  `PurePosixPath(relative_path).match(glob_pattern)`, for files and dataset
  folders alike:
  - Today `rglob(glob_pattern)` both walks and filters. Once the walk is
    `os.walk`, the filter must give the same results, or existing users
    silently get other files.
  - `match` matches at any depth, as `rglob` does (`"run_*/*.mcap"` also
    matches `a/run_01/x.mcap`), while `fnmatch` would not.
  - The only difference is with `**`, which `match` treats like `*`:
    `"**/*.mcap"` no longer matches a file at the root of the watched
    folder. I checked it on Python 3.11, 3.12 and 3.13, together with the
    symbolic links, which neither `rglob` nor `os.walk` follows into a
    folder.
  - A pattern like `"*.mcap"` keeps the current behavior and ignores every
    dataset.

### When a LeRobot dataset is complete

While LeRobot records a dataset, it keeps two Parquet files open: the data
file of the current episodes, in `data/`, and the metadata file of the
episodes, in `meta/episodes/`. Their footer is written only when they are
closed, either because they reached their maximum size or because the
recording is finalized. Until then, they cannot be read: the SDK fails to
open the dataset with `Parquet magic bytes not found in footer`.

LeRobot also writes the metadata of the episodes only every 10 episodes,
by default. So `meta/episodes/` appears only after the first 10 episodes,
or when the recording is finalized. Until then, the folder is not a
dataset for `LeRobotLoader.is_dataset()`: the scan enters it, finds no
supported file, and the dataset has no table yet.

The age of the files is not enough to know that a recording is over:
between two episodes, `lerobot-record` waits 60 seconds by default, longer
than the 30 seconds of `--min-file-age`. With only the age, the Watchdog
would open the dataset during a pause, fail, and quarantine it.

The episodes to ingest are the ones listed in the files of
`meta/episodes/` whose key is not in the table of the dataset yet.
`total_episodes` in `meta/info.json` is not used to find them. A dataset
is complete when:

1. No file of the dataset changed in the last `min_file_age_s` seconds, if
   it is set.
2. Every Parquet file in `meta/episodes/` has its footer.
3. The data file of every episode to ingest exists and has its footer.

The checks run in this order, the cheapest first.

A Parquet file has its footer when `pyarrow.parquet.read_metadata(path)`
succeeds. It reads only the end of the file, never the data.
`pyarrow.lib.ArrowInvalid` (the file is still being written, or is
truncated) and `FileNotFoundError` mean that the file is not ready, so the
dataset waits for the next scan. Any other error is raised.

### What a scan does with a LeRobot dataset

At every scan, the Watchdog lists the episodes of the files of
`meta/episodes/`. The ones whose key is not in the table of the dataset are
new. Then:

- **The dataset is complete and has new episodes**: they are marked
  `IN_QUEUE`, the dataset is queued with them, and its status becomes
  `PARTIAL`.
- **The dataset is complete and has no new episodes**: nothing is queued,
  and its status follows its entries, so it is `COMPLETED` when every
  entry is `LOADED`.
- **The dataset is not complete**: its status becomes `WAITING`, and no
  entry is added. The dataset is checked again at the next scan.
- **The dataset cannot be opened at all**, because its version is not 3.0,
  or its `meta/info.json` is invalid while older than `min_file_age_s`: its
  status becomes `INVALID`, and no entry is added. The dataset is checked
  again at the next scan, so fixing it is enough to ingest it.

In `single-pass` mode, a dataset that is not complete stays `WAITING`, and
the Watchdog ends without ingesting it.

The Watchdog logs the status of a dataset when it changes, not at every
scan.

### Ingesting a LeRobot dataset

#### The `episodes` option

- `LeRobotInjectionConfig` gets `episodes: Optional[List[int]]`. `None`,
  the default, ingests every episode, as today.
- The LeRobot injection commands get the matching `--episodes` flag:
  `mosaicolabs.lerobot_injector` and `mosaico inject lerobot`. It takes a
  list with the same syntax as `--column-names` in each command.
- An index that is not in the dataset raises `ValueError` before
  connecting.
- Only the selected episodes are validated, and "every episode failed"
  counts only the selected ones.
- The injector exposes the episodes it ingested in the last run as
  `ingested_episodes`, next to `failed_episodes`. Both are filled also
  after an interruption (`Ctrl-C`) or an error.

#### The queue

Today the queue holds one `FileRef` per file, and the consumer injects it.
A dataset needs a different item: the dataset folder and the episodes to
ingest. So a new frozen dataclass, next to `FileRef`, describes it:

```python
@dataclass(frozen=True)
class DatasetRef:
    relative_path: str
    episodes: Tuple[int, ...]
```

The queue holds either of the two, and the consumer chooses the injector by
type. `FileRef` stays as it is, since its `size` and `mtime_ns` mean
nothing for a folder. `FileSource.get_local_path()` accepts both, and
returns the local folder of a `DatasetRef`.

#### The Watchdog

- A queued dataset is ingested by one run of `LeRobotInjector`, with the
  new episodes, and with the same settings as the other injectors of the
  Watchdog: no user metadata, `on_error=Delete` (an episode that fails is
  not kept), `topics_on_error=Raise`, and the connection and log settings
  of the Watchdog.
- Right before each run, the retry runs included, the consumer checks
  again that the dataset is complete, since a recording may have been
  resumed while the dataset was in the queue. `LeRobotInjector` reads
  every file of `meta/episodes/` when it opens the dataset, so a new file
  without its footer would fail the run, and quarantine episodes that are
  fine. If the dataset is no longer complete, its `IN_QUEUE` entries are
  removed, so its episodes are new again, and its status becomes
  `WAITING`. No episode counts as failed.
- The results are recorded after the run, from `failed_episodes` and
  `ingested_episodes`.

### Errors and retries

The error policy of the Watchdog, `on_error`, applies to each episode:

- `quarantine`: the episodes that failed are marked `QUARANTINED`.
- `retry`: the episodes that failed are ingested again, in a new run with
  only them, up to `retry_number` times. Then they are marked
  `QUARANTINED`.
- `raise`: the ingested episodes are marked `LOADED`, then the Watchdog
  stops with the error. The failed episodes stay `IN_QUEUE`, so they are
  new again at the next start.

When a run stops with an error before reaching some episodes, for example
because the connection to `mosaicod` is lost, these episodes count as
failed. A `Ctrl-C` is not an error: as for a file today, the ingested
episodes are marked `LOADED`, the others stay `IN_QUEUE`, so they are new
again at the next start, and the Watchdog stops.

The injector creates the sequence of an episode before ingesting it, and
the creation fails if the sequence already exists. In this case the
existing sequence is not modified, and the episode fails with
`already exists`. I checked this on a local `mosaicod`: running the
injector twice on the same dataset leaves the sequences of the first run
as they were, with the same creation time, size and session.

### Sequence names

The prefix of the sequences of a dataset is built by a dedicated function,
from the path of the dataset folder, with the same rules as the name of a
file: the folders are joined with `-`, the characters a sequence name
cannot hold become `_`, and the leading `-` and `_` are dropped. So the
episodes of `run_01/pusht` become `run_01-pusht_episode_000000`,
`run_01-pusht_episode_000001`, and so on.

`sequence_name_from_fileref` is not used, because it splits the path on the
last `.` to find the extension of a file: it turns `run_01/pusht` into
`run_01_pusht`, and `pusht.v2` into `pusht__v2`.

These names never clash with the names of files, which always end with
`__<extension>`, such as `run_01-drive__mcap`. As for files, two dataset
paths can give the same prefix, such as `a-b/c` and `a/b-c`: the episodes
of the second dataset then fail with `already exists`.

### Configuration

The Watchdog gets no new option, in `WatchdogConfig` or in the CLI. The
visible change is in its behavior: a Watchdog running on a folder that
holds LeRobot datasets now ingests them, where today it ignores them. A
user who does not want this can set `glob_pattern`.

The documentation of the Watchdog (`docs/main/docs/learn/watchdog.mdx` and
`docs/py/docs/SDK/watchdog.md`) describes the status file, the datasets,
when they are ingested, and the changes listed in
[Drawbacks](#drawbacks). It states that a crashed recording stays
`WAITING`, since its files never get their footers.

## Drawbacks

- **The state files are replaced, without migration.** Users read and edit
  these files, so this is a breaking change, and the pull request uses a
  `!` title. After the upgrade, the files listed in the old state files
  are tried again: their sequences already exist, so they fail and are
  quarantined.
- **Hidden files and folders are ignored for every type.** An MCAP file or
  a ROS bag whose name starts with `.`, or that is in a hidden folder, is
  no longer ingested.
- **`**` in `glob_pattern` behaves like `*`.** `"**/*.mcap"` no longer
  matches a file at the root of the watched folder.
- **The behavior changes for existing users.** A Watchdog already running
  on a folder with LeRobot datasets starts ingesting them after the
  upgrade.
- **A killed Watchdog cannot record its results.** If the Watchdog process
  is killed during a run (`SIGKILL`, power loss), the episodes ingested in
  that run have no entry in the table of the dataset. At the next run their
  sequences already exist, so they fail and are quarantined, although they
  are in Mosaico. `Ctrl-C` and errors are not affected, since the results
  are recorded before the Watchdog stops.
- **A dataset that never becomes complete is never ingested.** A recording
  that crashes before it is finalized leaves its files without a footer,
  and the dataset stays `WAITING` forever.
- **Camera data recorded as video is not ingested.** LeRobot records the
  cameras as video by default, and the LeRobot Bridge does not support
  video features yet: it skips them with a warning. With the Watchdog,
  nobody may read that warning.
- **Every scan checks every dataset.** To find new episodes and compute
  the status, the Watchdog checks the modification time of the files of
  each dataset and lists the episodes of `meta/episodes/` at every scan,
  also for a dataset that is fully ingested.
- **The status file grows, and is rewritten whole.** It gets one line per
  episode, so a dataset of 1,000 episodes adds 1,000 lines, which the
  Watchdog reads at every scan and writes again at every change.
- **A manual edit can undo a change of the Watchdog.** An editor that
  saves a copy of the file opened before a change of the Watchdog removes
  that change. A file recorded as `LOADED` in the meantime is then tried
  again, fails with `already exists`, and is quarantined.
- **The episode index identifies an episode.** If a dataset is rewritten
  under the same path, with other episodes under the same indexes, the
  Watchdog considers them already ingested.
- **The LeRobot Bridge gets a new option** (`episodes`) and a new property
  (the episodes ingested), which it has to keep.

## Alternatives

- **Import the state files at the first start.** The paths of
  `.already_loaded.txt` become `LOADED` entries, and those of
  `.quarantine_file.txt` become `QUARANTINED` entries. It avoids trying
  again every file already ingested, but the Watchdog keeps code to read
  the old format.
- **Keep the state files, with one line per episode.** An episode is
  written as the path of its dataset, then `/episode_` and its index, such
  as `run_01/pusht/episode_000042`. It needs no migration, but the files
  cannot show the status of a dataset, such as a dataset waiting for its
  recording to end.
- **Ingest a dataset once, as a whole.** The dataset path is recorded like
  a file, and the dataset is never checked again. It is simpler, but the
  new episodes of a resumed recording are never ingested, a retry ingests
  every episode again, and a run where only some episodes fail has no good
  result: recording it as ingested loses the failed episodes, and
  quarantining it hides the ingested ones.
- **Ask `mosaicod` which episodes exist.** Instead of recording the
  episodes, the Watchdog skips those whose sequence already exists. It
  needs no entries in the status file, but a sequence with the same name
  may come from another source, and an episode that failed was deleted, so
  it would be tried again at every scan.
- **Use only the age of the files.** It fails with the default settings of
  `lerobot-record`, as explained in
  [When a LeRobot dataset is complete](#when-a-lerobot-dataset-is-complete).
- **A marker file.** The dataset is ingested only once a file such as
  `.ready` appears in it. It is reliable, but LeRobot does not write it, so
  every user would have to add this step.
- **A new option to enable datasets.** Datasets are ingested only with an
  option such as `--lerobot`. It avoids the change of behavior, but it adds
  an option for something the Watchdog can detect alone.

## Out of Scope

These questions are related to this RFC, but they depend on decisions
taken elsewhere, so they do not block its approval.

- **Video features.** Ingesting the cameras recorded as video is a change
  of the LeRobot Bridge. The Watchdog will then need one change: a dataset
  is complete only when the video files of its episodes are complete too.
- **Object stores.** The Watchdog does not read object stores yet
  (`ObjectStoreFileSource` is not implemented). Datasets in an object store
  are answered together with the files.
- **Datasets on the Hugging Face Hub.** The Watchdog reads only local
  folders.
- **Datasets rewritten under the same path.** Recognizing that an episode
  changed needs a way to identify its content, which LeRobot does not
  provide.
- **Settings for each dataset**, such as column filters or user metadata.
  The Watchdog has no such settings for files either.

## Open Questions

Each question is followed by a proposal, as a starting point for the
discussion.

- **Question:** Should the Watchdog ingest datasets by default, or only
  when an option enables them?
  - **Proposal:** by default, since ingesting what it can is the purpose
    of the Watchdog. `glob_pattern` can exclude them, and the documentation
    of the Watchdog describes the change.
- **Question:** Should a dataset recorded with video be ingested without
  its camera data?
  - **Proposal:** yes, as the LeRobot Bridge does today, so that the other
    features are ingested. The documentation of the Watchdog explains it,
    and the Watchdog logs the skipped features of each dataset once.

## From RFC to Discussion

Once this RFC is approved, it is split into the parts below, as described
in [From an RFC to the code][rfc-to-code]. Each part becomes a discussion
in the [Issue category][discussions] of the Mosaico discussions.

Parts 1, 2 and 3 are independent, and part 4 needs all of them.

### 1. Ingesting some episodes of a dataset

`LeRobotInjector` gets the `episodes` option, the `--episodes` flag of the
two LeRobot injection commands, and exposes the episodes ingested in the
last run, also after an interruption or an error.

- **Sections:** [Ingesting a LeRobot dataset](#ingesting-a-lerobot-dataset)
  (The `episodes` option)
- **Modules:** `mosaicolabs.bridges.lerobot`, `mosaicolabs_cli`

### 2. The status file

`.dataset_status.toml` replaces the state files, with the datasets, the
entries, their validation, the atomic writes and the warning about the old
state files. This part covers the MCAP files and ROS bags, and part 4 adds
the rules of the LeRobot datasets. The documentation of the Watchdog
describes it. This part is a breaking change.

- **Sections:** [The status file](#the-status-file)
- **Modules:** `mosaicolabs.watchdog` (`file_state_store.py`,
  `watchdog.py`), and the documentation of the Watchdog

### 3. The scan with `os.walk`

The scan walks the folder with `os.walk`, ignores the hidden files and
folders, and matches `glob_pattern` with `PurePosixPath.match`. Part 4
adds the dataset folders to the scan. This part is a breaking change.

- **Sections:** [Which files and folders a scan
  sees](#which-files-and-folders-a-scan-sees)
- **Modules:** `mosaicolabs.watchdog` (`file_source.py`), and the
  documentation

### 4. Ingesting the LeRobot datasets

The scan finds the dataset folders, does not enter them, matches them with
`glob_pattern` and checks whether they are complete. The status file
records their episodes and their status, with `WAITING`, `INVALID` and the
warning about the watched folder. The queue carries `DatasetRef`, and the
consumer ingests the datasets with `LeRobotInjector` and applies
`on_error` to each episode. The documentation of the Watchdog describes
the datasets.

- **Sections:** [The status file](#the-status-file) (the LeRobot rules),
  [Which files and folders a scan
  sees](#which-files-and-folders-a-scan-sees) (the dataset folders),
  [When a LeRobot dataset is
  complete](#when-a-lerobot-dataset-is-complete), [What a scan does with a
  LeRobot dataset](#what-a-scan-does-with-a-lerobot-dataset), [Ingesting a
  LeRobot dataset](#ingesting-a-lerobot-dataset) (The queue, The
  Watchdog), [Errors and retries](#errors-and-retries), [Sequence
  names](#sequence-names), [Configuration](#configuration)
- **Modules:** `mosaicolabs.watchdog` (`file_source.py`, `dispatcher.py`,
  `helpers.py`, `file_state_store.py`, `watchdog.py`), and the
  documentation
- **Open questions:** datasets by default, datasets with video

[issue]: https://github.com/mosaico-labs/mosaico/issues/1291
[lerobot]: https://github.com/huggingface/lerobot
[rfc-to-code]: https://github.com/mosaico-labs/rfcs#from-an-rfc-to-the-code
[discussions]: https://github.com/mosaico-labs/mosaico/discussions/categories/issue
