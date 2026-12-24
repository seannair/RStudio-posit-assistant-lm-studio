# Using a local LM Studio model in RStudio with Posit Assistant

How to set up a local model in RStudio's Posit Assistant and give it its full abilities (vision, tool use, long context and thinking).

## The problem

LM Studio works with Posit Assistant out of the box, but the assistant does not find out what your model can do. For every LM Studio model it assumes:

| Ability | What Posit Assistant assumes |
|---|---|
| Vision | No |
| Tool use | No |
| Longest reply | 2,048 tokens |
| Longest input | 4,096 tokens for most models (a few name patterns get more) |

Typical symptoms:

- The assistant makes a plot, then says it cannot see it because the model does not support images.
- `No available summary model can accept the finalized compaction request`
- The context display shows about 4,096 tokens, whatever you set in LM Studio.

The fix is to describe your model in one settings file, `providers.json`.

## Files here

| File | Purpose |
|---|---|
| [`providers.template.jsonc`](providers.template.jsonc) | Template with comments, for any model. **Start here.** |
| [`settings.example.json`](settings.example.json) | Optional: makes your model the default |
| [`examples/`](examples) | Complete settings that have been tested, one file per model |

## Step 1: Set up the model in LM Studio

1. Download your model. For vision, a GGUF model also needs its `mmproj` file in the same folder.
2. Choose a **context length** and load the model. Note the number.
3. Start LM Studio's local server.

## Step 2: Install Posit Assistant and connect LM Studio

Already chatting with a local model in Posit Assistant? Skip to Step 3.

You need [R](https://cran.r-project.org/) and a current version of [RStudio](https://posit.co/download/rstudio-desktop/). Posit Assistant needs RStudio 2026.04.0 or later, but early versions did not support local models, so install the latest.

1. Open RStudio and click the **Posit Assistant** icon at the top right of the toolbar.
2. In the pane that opens, click **Install Posit Assistant** and wait for it to finish.
3. If RStudio asks whether you trust the workspace, check that it is your own project folder, then accept.
4. Click **Configure provider**.
5. Find **LM Studio (Local)** in the list and click **Connect**. The address should be `http://localhost:1234/v1`.
6. Choose your model from the model menu in the chat pane and send a short message, such as `Hello`.

If you get a reply, the connection works. The model is still limited at this point; the next steps fix that.

You do not need a Posit AI Pass subscription or an API key for a local model. Some older articles say that you do, because the first versions worked only with Posit's own service.

To get back to this screen later, click the gear icon in the pane and choose **Configure AI providers**.

If LM Studio does not connect, check that its local server is running and that a model is loaded.

## Step 3: Look up your model's details

With the model loaded, open this address in a web browser:

<http://localhost:1234/api/v1/models>

Find your model. These are the parts you need (the full entry is longer):

```json
{
  "loaded_instances": [
    {
      "id": "qwen3.8-27b",
      "config": { "context_length": 102400 }
    }
  ],
  "max_context_length": 262144,
  "capabilities": {
    "vision": true,
    "trained_for_tool_use": true,
    "reasoning": { "allowed_options": ["low", "medium", "high"] }
  }
}
```

| LM Studio shows | What it means | Use it for |
|---|---|---|
| `id`, under `loaded_instances` | The model's exact name | The model name in `overrides` |
| `vision` | Whether it can see images | `supportsImages`, `supportsToolResultImages` |
| `trained_for_tool_use` | Whether it can use tools | `supportsTools` |
| `context_length`, under `config` | The context you loaded it with | `maxContextLength` |
| `allowed_options`, under `reasoning` | Its thinking levels, if it has any | `thinkingEffortLevels` |

Use `context_length`, **not** `max_context_length`. The second is what the model could support, not what you have loaded.

LM Studio has two similar addresses, and this guide uses both:

| Address | What it is | Used for |
|---|---|---|
| `http://localhost:1234/v1` | The OpenAI-compatible interface | The `endpoint` setting in `providers.json` |
| `http://localhost:1234/api/v1/models` | LM Studio's own interface | Looking up your model's details in this step |

Do not put the `/api/v1` address in `providers.json`.

LM Studio versions before 0.4.0 use `http://localhost:1234/api/v0/models` instead, which shows similar details under different names: `type` is `vlm` for a vision model, and the context you loaded is `loaded_context_length`.

## Step 4: Edit `providers.json`

1. Close RStudio.
2. Open the settings folder:
   - Windows: `C:\Users\<your name>\.posit\ai\`
   - macOS and Linux: `~/.posit/ai/`
3. If `providers.json` exists, make a backup copy. If you already use other providers, add only the `lmstudio` section to your file.
4. Copy in the contents of `providers.template.jsonc` and change the values marked `CHANGE`.
5. Save it as `providers.json`. On Windows, check that Notepad has not named it `providers.json.txt`.

Comments starting with `//` are allowed in this file. Keep your own copy of the commented version, in case the assistant rewrites the file when you change settings in RStudio.

### What each setting does

| Setting | Meaning |
|---|---|
| `endpoint` | LM Studio's address. Change it if LM Studio uses another port or computer. |
| `discovery` | `auto` lists the models LM Studio reports. |
| `allow` | Optional. Shows only the models you list. Leave it out to show them all. |
| `overrides` | Your corrections, one entry per model `id`. |
| `name` | The name shown in RStudio. Can be anything. |
| `maxContextLength` | Total context: input plus reply. |
| `maxInputTokens` | The most that can be sent to the model. **Do not leave this out.** |
| `maxOutputTokens` | The longest reply, including thinking. |
| `supportsTools` | Lets the assistant run R code, read files and so on. |
| `supportsImages` | Lets you paste images into the chat. |
| `supportsToolResultImages` | Marks the model as able to see images that tools produce, such as R plots. Set it to match `supportsImages`. |
| `supportedInputMediaTypes` | Image formats to send. Leave out for text-only models. |
| `supportsWebSearch` | The provider's own web search. Keep `false`. |
| `thinkingEffortLevels` | Thinking levels offered. Leave out if your model has none. |

### Choosing the three token numbers

```
maxInputTokens + maxOutputTokens = maxContextLength
```

`maxInputTokens` is the easy one to miss. If you set only `maxContextLength`, the old input limit (usually 4,096) stays in force and long chats still fail.

Posit Assistant starts summarising older messages 30,000 tokens **before** the input limit. With a small context that leaves little or no room, so lower that margin in `settings.json` (Step 5).

Starting points:

| `maxContextLength` | `maxOutputTokens` | `maxInputTokens` | Margin | Summarising starts at |
|---:|---:|---:|---:|---:|
| 32768 | 4096 | 28672 | 8000 | 20,672 |
| 65536 | 8192 | 57344 | 30000 (default) | 27,344 |
| 102400 | 16384 | 86016 | 30000 (default) | 56,016 |
| 131072 | 16384 | 114688 | 30000 (default) | 84,688 |

Only the 102400 row has been tested; the others are calculated.

**If you change the context length in LM Studio, change these numbers too.**

### More than one model

Add another entry inside `overrides`, separated by a comma. Any model without an entry keeps the poor defaults.

## Step 5 (optional): Set the default model

This is a different file in a different folder:

- Windows: `C:\Users\<your name>\.posit\assistant\settings.json`
- macOS and Linux: `~/.posit/assistant/settings.json`

Back it up, then add the parts you need from `settings.example.json`.

| Setting | Meaning |
|---|---|
| `defaultModel` | The model for new chats. It must be written as `{ "provider": ..., "id": ... }`. Leave out `thinkingEffort` if your model has no thinking levels. |
| `classifierModels` | The model that checks whether actions are safe in auto mode. It must be a list, in `[ ]`. |
| `features.autoCompactTokenBuffer` | The margin described above. Only needed for small contexts. The default is 30000. |

If the format is wrong, the assistant rejects the setting without an obvious message in the chat.

## Step 6: Test it

Open RStudio, start a **new** chat, choose your model and paste:

> Run `set.seed(NULL); plot(runif(8), pch = sample(0:18, 8))` and, without printing any values, tell me from the image alone how many points are in the top half and what shapes they are.

Compare the answer with the plot. The values are random, so the model cannot work them out from the code. A small mistake in counting is a limit of the model; saying it cannot see the image means the settings are not being used.

## Troubleshooting

| Problem | Try this |
|---|---|
| The model still cannot see images | Check that the `id` matches exactly, that LM Studio shows `"vision": true`, and that the `mmproj` file is present. Then restart RStudio and start a new chat. |
| The settings seem to be ignored | Look for `WARN` lines in the log. On Windows it is `C:\Users\<your name>\AppData\Local\RStudio\log\positai.log`. |
| The model is not in the list | Check that LM Studio's server is running. If you used `allow`, add the model's `id` to it. |
| `Image file 'inline-image' has an empty base64 payload` | The assistant failed to process one image. Save it again as a new PNG and attach that, or start a new chat. |
| `[auto-mode] Classifier request timed out` in the log | The safety check allows 15 seconds, which a large local model can miss. Use a smaller, faster model in `classifierModels`, or do not use auto mode. |
| Errors after setting `thinkingEffortLevels` | Your model may not accept those levels. Remove the setting. |
| LM Studio requires an API token | The built-in LM Studio connection sends only a placeholder key. Turn the requirement off **only if** the server cannot be reached from other machines. |
| Replies get slow in long chats | Images stay in the conversation and are sent again. Start a new chat for a new task. |

## What this was tested with

- RStudio 2026.12.1+304 on Windows
- Posit Assistant 1.17.0
- Qwen3.8 27B (`unsloth`, `UD-Q4_K_XL`) with a 102,400-token context

With these settings, LM Studio's logs confirmed that images from RStudio reached the model and that the larger reply limit and thinking level were used. macOS, Linux and other models have not been tested.

The assumed defaults and the 30,000-token margin come from reading the installed Posit Assistant 1.17.0 code. Later versions may behave differently.

## Share your settings

If you get another model working, please open an issue or pull request with your `providers.json`, and say:

- the model, quant and context length
- your RStudio, Posit Assistant and LM Studio versions, and your operating system
- whether the plot test in Step 6 worked

Remove any API keys, private addresses and user names first.

## References

- [Posit Assistant: install in RStudio](https://assistant.posit.co/downloads/rstudio/)
- [Posit Assistant: providers](https://assistant.posit.co/docs/getting-started/providers/)
- [Posit Assistant: `providers.json`](https://assistant.posit.co/docs/reference/providers-config/)
- [Posit Assistant: full list of provider settings](https://assistant.posit.co/docs/reference/providers-settings/)
- [Posit Community: context window stuck at 4096](https://forum.posit.co/t/rstudio-lm-studio-local-model-posit-assistant-context-window-stuck-at-4096-regardless-of-lm-studio-config/217277)

This is an unofficial guide, not affiliated with Posit or LM Studio.
