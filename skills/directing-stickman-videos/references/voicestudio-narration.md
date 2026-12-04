# VoiceStudio narration from source

Run the OmniVoice inference CLI shipped in the VoiceStudio source tree to produce a local WAV. Install Git, `uv`, and FFmpeg before setup.

## Set up the source checkout

From the folder containing the Stickman checkout, run:

```bash
git clone --depth 1 --branch v0.5.8 https://github.com/debpalash/VoiceStudio.git voicestudio-source
uv sync --project voicestudio-source --frozen --no-default-groups --python 3.11
```

The first synthesis may download the `k2-fsa/OmniVoice` checkpoint and its audio tokenizer from Hugging Face. The CLI selects the available device by default.

## Generate the narration

In the video project folder, save the exact spoken text as `narration.txt`. Set `VOICESTUDIO_SOURCE` to the absolute path of the source checkout, then run:

```bash
"$VOICESTUDIO_SOURCE/.venv/bin/omnivoice-infer" \
  --language fr \
  --text "$(cat narration.txt)" \
  --output narration.wav

ffprobe -v error -show_entries format=duration -of default=nw=1 narration.wav
```

For offline synthesis, set `OMNIVOICE_CHECKPOINT` to the path of a complete cached checkpoint with an `audio_tokenizer/` directory. Add `--model "$OMNIVOICE_CHECKPOINT"` to the command and prefix it with `HF_HUB_OFFLINE=1`. The verified checkpoint is [OmniVoice revision `c5fdb5c`](https://huggingface.co/k2-fsa/OmniVoice/tree/c5fdb5ccb189668d56333f77ba2629f4cd7535f4).

This command uses automatic voice selection. To keep the same approved voice across episodes, use a reference recording you have permission to use and pass its matching transcript via `--ref_audio` and `--ref_text`. Keep reference recordings in the video workspace.

In a Code Engine project using the shared manifest, set `voice.path` to `narration.wav`. For other styles, use their narration input. Time captions and shots against the generated WAV and reuse the accepted audio for the preview and full render.
