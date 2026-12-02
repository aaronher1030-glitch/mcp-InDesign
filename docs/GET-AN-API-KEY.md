# Get an API key — no technical setup

The Copilot panel needs a **model** to think with, and a model needs an **API
key**. Think of the key as a password that lets the panel talk to the AI company
you choose. You do not need to install anything, edit files, or understand
"endpoints".

You only need three things:

1. Adobe InDesign open with the **InDesign Copilot** panel showing.
2. An account with OpenAI or Anthropic (a normal sign-up, like any website).
3. Five minutes.

## The short version

1. In InDesign, open **Window → Plugins → InDesign Copilot**.
2. Press **Model** in the panel header.
3. Choose your provider in the **Provider** list:

   | Choice | Company | Notes |
   |---|---|---|
   | **OpenAI (or compatible)** | OpenAI (the ChatGPT company) | Best default. Also works with OpenRouter, Groq, Together, local Ollama or LM Studio. |
   | **Anthropic (Claude)** | Anthropic (the Claude company) | Same steps, different website. |

4. Press **Get an API key**. Your normal browser opens the provider's key page.
5. Sign in, or create an account if you do not have one yet.
6. Press the button that creates a key — it is called **Create new secret key**
   at OpenAI and **Create key** at Anthropic. Give it any name, such as
   `InDesign`.
7. Copy the key. It is a long string that starts with `sk-` (OpenAI) or
   `sk-ant-` (Anthropic). Copy it right away: the page shows it only once.
8. Go back to InDesign and paste it into the **API key** box.
9. Press **Send** with a message such as *"Move the headline down 12 points"*.

The base URL and model are filled in for you. If you ever pick a different
provider or a different model, press **Use recommended settings** to fill them in
again. Changing the provider in the list also fills them in.

## About the key

- **It is not saved.** The panel keeps the key in memory for your messages, sends
  it only to the provider you chose, and then clears the box. Keep a copy in your
  password manager or a note, and paste it again when you start a new InDesign
  session.
- **The installer never asks for it** and never stores it. Neither does the MCP
  configuration, the plans, the artifacts or the logs.
- **You pay the provider, not this project.** API use is billed by your own
  account. OpenAI and Anthropic both need a paid account or a small amount of
  credit before a key will answer; expect a few dollars for everyday layout work.
- **A rejected key** shows `The model rejected the API key (401)`. That means the
  key is wrong, expired, or has no credit — make a new key on the same page.

## If the browser does not open

Press **Get an API key** again, or open the page yourself:

```text
OpenAI:    https://platform.openai.com/api-keys
Anthropic: https://console.anthropic.com/settings/keys
```

Sign in, create the key, and paste it into the panel exactly as described above.

## Using a local model instead (optional, advanced)

If you already run Ollama or LM Studio on this computer, you do not need a key:
choose **OpenAI (or compatible)**, press **Use recommended settings**, and change
the base URL to your local server (for example `http://127.0.0.1:11434/v1`) and
the model to the one you installed. Local models cost nothing and never leave
the computer.
