<div align="center">
  <img src="./assets/icon.png" width="88" alt="">
  <h1>Mugen</h1>
  <p><strong>ChatGPT and Claude in one Mac app.</strong><br>
  Compare two answers, turn an idea into a working project and pick up the conversation by voice.</p>
  <p><a href="https://github.com/TheMuffStuff/Mugen/releases/latest/download/Mugen-arm64.dmg"><img src="./assets/download.svg" width="288" alt="Download Mugen for Mac"></a></p>
  <p>Apple silicon · macOS 14 or later · Public preview<br>
  <a href="#install-mugen">Installation</a> · <a href="#try-it-in-five-minutes">First project</a> · <a href="https://github.com/TheMuffStuff/Mugen/releases">Release notes</a> · <a href="#send-feedback">Feedback</a></p>
  <img src="./assets/mugen.png" alt="Mugen in dark mode showing a new chat, the project chooser, model picker and voice controls" width="920">
</div>

## Install Mugen

You’ll need a Mac with an M-series chip, an internet connection and a supported ChatGPT or Claude subscription. One account is enough to get started. Check **Apple menu → About This Mac** for your chip and macOS version.

1. **Download** [Mugen-arm64.dmg](https://github.com/TheMuffStuff/Mugen/releases/latest/download/Mugen-arm64.dmg). Open the disk image, drag **Mugen** to **Applications** and eject the disk image.
2. **Connect an account.** Open Mugen from Applications. Click **Connections** beside Settings in the sidebar. Install **Codex** for ChatGPT, **Claude Code** for Claude, or both. Mugen runs these tools in the background. You don’t need the Codex desktop app.
3. **Sign in.** Follow the provider’s browser prompts. Return to Connections, choose **Check again**, review your usage settings and click **Save**.
4. **Start a chat.** Pick a model next to the microphone. You can ask a question right away without selecting a folder.

> **Before you open the preview**
>
> Apple hasn’t notarized this build. If macOS blocks it, check the [release notes and installer checksum](https://github.com/TheMuffStuff/Mugen/releases/latest). Keep Gatekeeper enabled. If you can’t verify the download, stop and [let us know](https://github.com/TheMuffStuff/Mugen/issues/new).

<details>
<summary>How do I check the download?</summary>

If the disk image is in Downloads, open Terminal and run

```sh
shasum -a 256 ~/Downloads/Mugen-arm64.dmg
```

Compare the full result before the filename with **Installer SHA-256** for the version you downloaded. If they differ, discard the file.

</details>

## Try it in five minutes

Choose **This computer → Choose project** and create an empty folder. Leave **Ask for permission** on and try this prompt.

> Build a one-page guide to a rainy day in my city. Ask which city first. Include three stops, a packing list and a link to preview the HTML.

Open the preview link in **Browser**. Ask for a change like “Swap the second stop for something free.” Open **Code** to see which files changed. Pin the reply you want to come back to.

| What you want to do | Where to start |
| --- | --- |
| Get a second opinion | Choose **Compare two models** in the model picker. Each model gets the same prompt in read-only mode. |
| Change direction mid-reply | Send another message while Mugen works. **Steer** updates the current reply. **Queue** saves your message for the next one. |
| Talk through an idea | Dictate with the microphone or start a live conversation in a supported ChatGPT chat. Use the speaker to hear a reply. |
| Find an earlier decision | Pin replies as chapters, jump through **Summary** or open **Gallery** to find a screenshot. |
| Keep work separate | Create a local profile for a different set of chats, projects and model preferences. |

## What stays on your Mac?

Mugen saves your chat history and preferences locally. Your selected provider processes prompts online and may receive relevant files, attachments and command output. Comparing models sends the prompt to both selected models. Use a sample folder for testing and keep secrets out of chats.

- **Read only** lets you explore a project without asking for edits.
- **Ask for permission** lets you review project access before work begins.
- **Auto approval** covers project work in the selected chat. If a command needs extra access, choose **Review command** in the reply to see what it wants.

Mugen uses subscription sign-in. No API key is required. Your plan’s limits still apply. Check paid extras and automatic credit purchases in your provider account before testing.

## Already have Mugen?

Open **Settings → Check for Updates**. Mugen checks for signed updates automatically when installed in Applications.

<details>
<summary>Update checks stopped after the GitHub rename</summary>

Download the newer <code>Luma-X.Y.Z.luma</code> package from the <a href="https://github.com/TheMuffStuff/Mugen/releases/latest">latest release</a>. Finish active work, then choose <strong>Settings → From file…</strong> and select the package. Mugen checks the signature and build number before installing. This one-time update restores automatic checks. For a fresh install, use the DMG instead.

</details>

## Send feedback

[Report a problem](https://github.com/TheMuffStuff/Mugen/issues/new) with your Mugen version, Mac chip, macOS version and the steps to reproduce it. Include what you expected and what happened. If something feels slow, tell us roughly how long it took.

Issues are public. Remove private messages, account details and project paths from screenshots and logs.

---

Mugen is independent of OpenAI, Anthropic and GitHub.
