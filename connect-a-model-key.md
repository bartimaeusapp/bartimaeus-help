# Connect a model key

Bartimaeus does not include model tokens. You connect a key from a supported provider, and your provider bills you directly for what the model uses. This is called BYOK — bring your own key.

## Get a key

Create an API key in your model provider's dashboard. Use a key made for this purpose, not your account password. If the provider lets you set a spending limit on the key, set one.

## Add it to Bartimaeus

Open **Settings → Model providers**, choose your provider, paste the key and save. The key is encrypted at rest and is never shown to the model or written to logs.

## Choose a model

Pick the model you want for new conversations. You can change it later. If a request fails because of the key or the provider, the agent tells you which one needs attention.

## Keep it safe

- Never paste a key into a chat message.
- Use a key with a spending limit where possible.
- Remove a key you no longer use from **Settings → Model providers**.

If you are not sure which provider to use, start with the one you already pay for.
