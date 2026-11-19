## AI Provider OpenAI

Connect Backdrop’s AI features to OpenAI models using an OpenAI API key. Use it for chat, image generation, search embeddings, speech generation and transcription, or content moderation. Choose a model that supports the task.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create an OpenAI API key and save it as a Backdrop authentication key. Manage keys at `admin/config/system/keys`. [API credentials](https://platform.openai.com/account/api-keys)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Choose a model for each operation you plan to use.

## Try it

Start with a short chat prompt. Try a separate request for each additional operation you configure. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Model selection

The adapter fetches the OpenAI model catalog and classifies models for text, image input, tools, reasoning, embeddings, image generation, speech, and moderation. Review OpenAI’s model reference before selecting a model for an operation. [OpenAI models](https://platform.openai.com/docs/models)

The adapter handles chat streaming, tool calls, and structured output through the applicable Chat Completions or Responses API route. Image generation and embeddings use their own endpoints. Speech features cover synthesis and transcription. Audio translation requires `whisper-1`.

## Troubleshooting

- For authentication or access errors, verify the selected key’s API project, billing, and access to the exact model.
- If a model is absent from a selector, verify the model appears in the API catalog and review **Model capabilities**.
- If a translation request fails, use `whisper-1`. Other transcription models use the transcription endpoint.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_openai/issues)
