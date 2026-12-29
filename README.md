# How To Build AI Software Without a $200/Month Subscription: My 5-Minute, 7-Model Setup

Combine one free desktop app with frontier-grade, open-source, uncensored (abliterated) AI models at up to 80% below standard rates.

You no longer need a $100 or $200 monthly AI subscription to start building real, powerful software, apps, websites or games.

In about five minutes, anyone can replace existing AI coding subscriptions — many of which lock you out the moment you use them too much — with one free desktop app (**OpenCode**) connected to **OpenScale**, an ultra-cheap LLM provider that lets you run frontier-grade, open-source, and uncensored (abliterated) AI models for up to 80% less than standard rates.

![OpenCode + OpenScale cheap coding setup](setup-diagram.webp)

## Step 1: Install OpenCode Desktop

Download the desktop installer for Windows or macOS from [opencode.ai](https://opencode.ai), run it, and open the OpenCode Desktop app.

## Step 2: Get Your OpenScale API Key & Top Up

Sign up with my referral link: [https://openscale.so/r/cew7nb4](https://openscale.so/r/cew7nb4) — you get some free credit right after signing up, plus bonus discounts.

Go to **API Keys**, create a new key, and copy it to your clipboard.

## Step 3: Create Your Global opencode.json Config File

Create a file named `opencode.json` in your global OpenCode folder (create the folders if they don't exist yet):

- **Windows:** `%USERPROFILE%\.config\opencode\opencode.json`
- **macOS:** `~/.config/opencode/opencode.json`
- `%USERPROFILE%` on Windows and `~` on Mac are just shortcuts for your main personal user folder—like `C:\Users\YourName` or `/Users/YourName`

Paste the configuration below into `opencode.json`, replace `"YOUR_OPENSCALE_API_KEY"` with your actual key, and save the file:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "openscale/deepseek/deepseek-v4.1-flash",
  "small_model": "openscale/qwen/qwen4-35b-abliterated",
  "compaction": {
    "auto": true,
    "keep": {
      "tokens": 15000
    },
    "buffer": "15%"
  },
  "agents": {
    "explore": {
      "model": "openscale/qwen/qwen4-35b-abliterated"
    },
    "compaction": {
      "model": "openscale/qwen/qwen4-35b-abliterated"
    },
    "general": {
      "model": "openscale/deepseek/deepseek-v4.1-flash"
    }
  },
  "providers": {
    "openscale": {
      "name": "OpenScale",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://api.openscale.so/v1",
        "apiKey": "YOUR_OPENSCALE_API_KEY"
      },
      "compatibility": {
        "reasoningField": "reasoning_content"
      },
      "models": {
        "deepseek/deepseek-v4.1-flash": {
          "name": "DeepSeek V4.1 Flash (Daily Default)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": { "context": 1048568, "output": 384000 },
          "cost": { "input": 0.06, "output": 0.24, "cache": { "read": 0.003 } }
        },
        "qwen/qwen4-35b-abliterated": {
          "name": "Qwen 4 35B Abliterated (Subagents & Docs)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": { "context": 1048576, "output": 131072 },
          "cost": { "input": 0.05, "output": 0.16, "cache": { "read": 0.0075 } }
        },
        "z-ai/glm-5.3-flash": {
          "name": "GLM 5.3 Flash (Cheap Vision & UI)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": { "context": 1048576, "output": 131072 },
          "cost": { "input": 0.12, "output": 0.4, "cache": { "read": 0.024 } }
        },
        "deepseek/deepseek-v4.1-flash-abliterated": {
          "name": "DeepSeek V4.1 Flash Abliterated (Uncensored Fast)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": { "context": 1048576, "output": 1000000 },
          "cost": { "input": 0.12, "output": 0.45, "cache": { "read": 0.019 } }
        },
        "z-ai/glm-5.3-abliterated": {
          "name": "GLM 5.3 Abliterated (753B Heavy Text & CLI) (Expensive)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text"],
            "output": ["text"]
          },
          "limit": { "context": 1048576, "output": 131072 },
          "cost": { "input": 1, "output": 2, "cache": { "read": 0.15 } }
        },
        "minimax/minimax-m4": {
          "name": "MiniMax M4 (3D, Visual UI & App Builder) (Expensive)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": { "context": 1000000, "output": 262144 },
          "cost": { "input": 0.76, "output": 2.945, "cache": { "read": 0.0475 } }
        },
        "moonshotai/kimi-k3.1-pro-abliterated": {
          "name": "Kimi K3.1 Pro Abliterated (Max-Power Flagship) (Expensive)",
          "capabilities": {
            "tools": true,
            "reasoning": { "supported": true },
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": { "context": 1048576, "output": 131072 },
          "cost": { "input": 1.5, "output": 3, "cache": { "read": 0.15 } }
        }
      }
    }
  }
}
```

Already have an `opencode.json` file? Keep any existing sections (such as `"mcp"` servers) and merge the `"model"`, `"small_model"`, `"agents"`, and `"providers"` blocks above into your file.

## Step 4: Verify & Switch Models in OpenCode Desktop

Open any project folder in OpenCode Desktop, click the model dropdown selector in the chat input bar, and choose **OpenScale** — all 7 models will appear, with DeepSeek V4.1 Flash (Daily Default) selected automatically.

Send a quick test message like *"Reply with OK"* to confirm everything connects properly.

## Recommended Security Upgrade: Move Your Key to an Environment Variable

Pasting your API key directly into `opencode.json` gets you running in seconds, but storing keys in plaintext config files risks accidental exposure if you ever share or back up your setup. Once you've confirmed everything works, move your key into an environment variable:

1. **Save the variable on your machine:**
   - **Windows:** Open the Start menu, search **Edit environment variables for your account**, click **New**, name it `OPENSCALE_API_KEY`, paste your key as the value, then quit and reopen OpenCode Desktop.
   - **macOS:** Open Terminal, run:
     ```sh
     echo 'export OPENSCALE_API_KEY="your_actual_key"' >> ~/.zshrc && source ~/.zshrc
     ```
     then restart OpenCode Desktop.

2. **Update `opencode.json`:** Replace `"apiKey": "YOUR_OPENSCALE_API_KEY"` with `"apiKey": "{env:OPENSCALE_API_KEY}"` so OpenCode loads the key securely from your system at runtime.

Want to try it? Sign up with my referral link — free credit straight after signing up: [https://openscale.so/r/cew7nb4](https://openscale.so/r/cew7nb4)

## Quick Model Selector Reference

| Dropdown Name | In / Out (per 1M) | How It's Used |
| --- | --- | --- |
| DeepSeek V4.1 Flash (Daily Default) | $0.06 / $0.24 | Selected automatically for 90% of daily coding, SQL, bug fixes, and screenshot checks |
| Qwen 4 35B Abliterated (Subagents & Docs) | $0.05 / $0.16 | Runs automatically in the background for codebase searches (@explore), chat titles, and compaction |
| GLM 5.3 Flash (Cheap Vision & UI) | $0.12 / $0.40 | Manual switch: cheap second opinion on UI components and screenshots |
| DeepSeek V4.1 Flash Abliterated (Uncensored Fast) | $0.12 / $0.45 | Manual switch: game combat/weapons logic or security testing without false refusals |
| GLM 5.3 Abliterated (753B Heavy Text & CLI) (Expensive) | $1.00 / $2.00 | Manual switch: heavy multi-file refactors and deep code audits (text-only) |
| MiniMax M4 (3D, Visual UI & App Builder) (Expensive) | $0.76 / $2.945 | Manual switch: 3D scripting pipelines, visual UI builds, and screenshot-heavy debugging |
| Kimi K3.1 Pro Abliterated (Max-Power Flagship) (Expensive) | $1.50 / $3.00 | Manual switch: hard architectural bugs or complex engine/C++ reasoning |
