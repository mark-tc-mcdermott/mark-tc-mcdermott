# Adding a local model across six runtimes

How I add a model to my self-hosted LLM lab and tune it for llama.cpp, LM Studio, Unsloth, TensorFold, mlx-lm and oMLX on a 64 GB Apple silicon Mac mini.

The `llm` command below comes from **llm-ops**, and `mlx-cluster` from **mlx-cluster-management**. Both repos are private, but the flags and tuning advice apply to the underlying tools too.

In llm-ops, one `model_NAME` block in `models.conf` covers llama.cpp, LM Studio, Unsloth and TensorFold. mlx-lm runs through `mlx-cluster`. oMLX is set up on its own and isn't wired into llm-ops.

`New-Model` and the repo names built from it are placeholders.

## 1. Add the block to `models.conf`

Delete any line that doesn't apply.

```bash
model_newmodel() {                       # letters, digits, underscores only
  # llama.cpp + Unsloth (GGUF)
  REPO="unsloth/New-Model-GGUF"
  INCLUDE="New-Model-UD-Q6_K_XL.gguf MTP/mtp-New-Model.gguf mmproj-F16.gguf"
  MODEL_FILE="New-Model-UD-Q6_K_XL.gguf"
  DRAFT_FILE="MTP/mtp-New-Model.gguf"    # only if the repo has an MTP head
  MMPROJ_FILE="mmproj-F16.gguf"          # only for vision
  PORT=8120                              # any free port
  CTX=65536                              # start here, raise after benchmarking
  # drop the --spec-* flags if there is no DRAFT_FILE
  EXTRA="--temp 1.0 --top-p 0.95 --top-k 20 --spec-type draft-mtp --spec-draft-n-max 3"
  UNSLOTH_EXTRA=""

  # LM Studio (MLX copy); without LMS_REPO it imports the GGUF
  LMS_REPO="lmstudio-community/New-Model-MLX-4bit"
  LMS_KEY="vendor/new-model"             # from: lms ls
  LMS_GET="vendor/new-model@4bit"
  # RUNTIME="lms"                        # uncomment to make LM Studio the default

  # TensorFold (MLX only)
  TF_REPO="$LMS_REPO"                    # same repo = weights downloaded once
  TF_DRAFTER="z-lab/New-Model-DFlash"    # "none" = off, "" = auto
  TF_CTX=65536
  TF_EXTRA="--temperature 1.0 --top-p 0.95 --top-k 20 --parallel 1"
}
```

Then add `newmodel` to `ALL_MODELS` at the bottom of the file. Take sampling values from the model card. Keep weights plus context under the GPU wired limit (56 GB on my 64 GB Mac).

## 2. Tune each runtime

| Runtime | What matters most |
|---|---|
| **llama.cpp** | Use an MTP head if there is one (2.0–2.9× decode in my tests). For MoE models add `-ub 2048` (+28% prefill); leave dense models at 512. |
| **LM Studio** | `llm` only sets GPU offload and context. Set sampling in My Models → gear, plus flash attention and KV cache for a GGUF. `lms load` has `--speculative-draft-mtp`, but `llm` doesn't pass it. |
| **Unsloth** | It picks its own sampling, so only add model-specific extras such as reasoning effort. |
| **TensorFold** | A matching DFlash drafter matters most: Qwen3.8-27B wrote code at 103 tok/s (4-bit MLX + DFlash2) vs 26 on llama.cpp (Q6 GGUF + MTP). Use `--parallel 1` for one user. If it refuses the model, record the reason in `TF_BLOCKED`. |

## 3. Download, test, benchmark

If models live on an external drive, plug it in first.

```bash
llm cmd newmodel -r all                  # dry run: print each runtime's command
llm download newmodel -r llama
llm download newmodel -r lms
llm download newmodel -r tensorfold      # also gets the drafter
llm start newmodel -r llama && llm test newmodel
llm bench newmodel -r llama              # repeat with lms, tensorfold
python3 scripts/llm-bench.py --compare ~/llm/bench/*-newmodel-*.json
```

Set `RUNTIME=` to the winner. To try a setting without editing the file:

```bash
LLM_CTX=131072 llm bench newmodel -r llama
```

## 4. mlx-lm

```bash
mlx-cluster config alias newmodel mlx-community/New-Model-4bit
mlx-cluster up newmodel --on mini -- --temp 1.0 --top-p 0.95 --top-k 20 --max-tokens 8192
mlx-cluster bench
```

Everything after `--` goes to `mlx_lm.server`.

- **Defaults:** always set sampling and `--max-tokens`; the server defaults are temperature 0 and 512 tokens.
- **Context:** `mlx_lm.server` has no context limit flag. `mlx-cluster --context` only affects its fit estimate, so cap the prompt cache with `--prompt-cache-bytes`.
- **Memory:** `--kv-bits 8` saves memory but turns off batching.
- **Speculative decoding:** use `--draft-model` with a small compatible model.

## 5. oMLX

These steps come from the [oMLX README](https://github.com/jundot/omlx). I haven't tested them yet.

```bash
brew tap jundot/omlx https://github.com/jundot/omlx
brew install jundot/omlx/omlx            # add --with-custom-kernel if you have full Xcode
hf download mlx-community/New-Model-4bit --local-dir ~/models/mlx-community/New-Model-4bit
omlx serve --model-dir ~/models --memory-guard-gb 48 --hot-cache-max-size 20% \
  --paged-ssd-cache-dir ~/.omlx/cache
```

Set sampling, alias and pinning at `http://localhost:8000/admin`, which also has a benchmark. LM Studio's models folder has the same `org/model` layout, so it may work as `--model-dir`, but the README doesn't confirm that.

`llm start` doesn't stop oMLX or mlx-lm servers. Stop those first to free memory.

## 6. Finish up

1. Bump `VERSION` and add a `CHANGELOG.md` entry.
2. Run `./scripts/gen-notes.sh`, then `bash tests/run.sh`.
3. Add the model to the tables in `README.md` and the notes index by hand.
4. Add the new port to model-gateway's `herdr.ports`, then run `gw restart && gw models refresh`.
5. Commit and tag.

## Keeping it current

- **Retest blocked models after a TensorFold upgrade.** My `TF_BLOCKED` reasons date from 1.3.7 or earlier, and I now run 1.4.7: `LLM_TF_FORCE=1 llm bench NAME -r tensorfold`.
- **Check the shared `--parallel` value.** `TF_COMMON` currently has 3, while the changelog says 6. A model's own `TF_EXTRA` overrides it.

*Last checked December 2026.*
