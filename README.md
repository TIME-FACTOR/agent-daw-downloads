# Agent DAW downloads

What [Agent DAW](https://github.com/TIME-FACTOR/agent-daw) downloads when you ask it to, served
from here so the app talks only to Agent One's own addresses and to the authors of what you
install. Nothing here runs by itself: Agent DAW checks every file's size and SHA-256 before it
uses it.

| File | What Agent DAW uses it for |
|---|---|
| [`plugins.json`](plugins.json) | **Settings → Downloads → Plug-ins**: free, open-source plug-ins you can install in one click |
| [`samples.json`](samples.json) | **Settings → Downloads → Sample packs**: free sample packs and instruments |
| [Release `htdemucs-v1`](../../releases/tag/htdemucs-v1) | **Separate stems**: the Demucs v4 model as ONNX |
| [Release `onnxruntime-1.23.2`](../../releases/tag/onnxruntime-1.23.2) | The runtime the AI models run on, one library per platform, with its licence and notices |

Interface languages live in [agent-daw-translations](https://github.com/TIME-FACTOR/agent-daw-translations).

## The plug-in and sample lists

Every download in the lists is the author's own file: a release file on the project's GitHub,
or for a few sample packs an archive of one exact commit. The lists are built by
[`scripts/agentdaw/registry.py`](https://github.com/TIME-FACTOR/agent-daw/blob/develop/scripts/agentdaw/registry.py)
in the Agent DAW repository, which checks each file against what GitHub reports for it — the
release must exist, the size must match, and so must the SHA-256 wherever GitHub publishes one —
and takes each description, licence and topic list from the project's own repository, in the
author's words. An entry whose file is gone or differs is left out.

The plug-ins and samples belong to their authors and come under their own licences, stated in
each entry. The list of projects started from the public index of Nota's plug-in and sample
registries.

## The AI files

The files on the two releases are byte-for-byte the ones Agent DAW's code pins (it checks each
SHA-256):

- `htdemucs.onnx` — [Demucs v4](https://github.com/facebookresearch/demucs) by Meta AI (MIT),
  exported to ONNX by [nota-models](https://github.com/nota-daw/nota-models) (MIT).
- `onnxruntime-1.23.2-*` — [ONNX Runtime](https://github.com/microsoft/onnxruntime) 1.23.2 by
  Microsoft (MIT), with its `LICENSE.txt` and `ThirdPartyNotices.txt`.

Their licences are in [LICENSES](LICENSES).
