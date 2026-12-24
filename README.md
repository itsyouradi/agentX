![agentX — AI in the Chrome side panel](screenshots/banner.png)

<p align="center">
  <strong><a href="https://agentx-itsyouradi.netlify.app/">Explore agentX</a></strong> &nbsp; · &nbsp;
  <a href="https://agentx-itsyouradi.netlify.app/assets/showcase.mp4">Watch the 68-second tour</a> &nbsp; · &nbsp;
  <a href="https://agentx-itsyouradi.netlify.app/#privacy">Try the privacy preview</a>
</p>

**agentX** is a Chrome extension for working with the page you have open. Ask a question about a long article, move to the next page of results or investigate a layout problem from the same side panel. Choose a cloud provider or connect a model running on your computer.

[![The agentX product site with its fox mascot, demo and supported model providers](screenshots/overview.png)](https://agentx-itsyouradi.netlify.app/)

## Three modes

The [interactive examples](https://agentx-itsyouradi.netlify.app/#features) illustrate what each mode does. Select an image for a larger view.

<table>
<tr><th width="33%">Ask</th><th width="33%">Act</th><th width="33%">Dev</th></tr>
<tr>
<td valign="top"><a href="screenshots/ask.png"><img src="screenshots/ask.png" alt="Ask mode with a page summary prompt"></a></td>
<td valign="top"><a href="screenshots/act.png"><img src="screenshots/act.png" alt="Act mode with a prompt to open the next page"></a></td>
<td valign="top"><a href="screenshots/dev.png"><img src="screenshots/dev.png" alt="Dev mode with a layout inspection prompt"></a></td>
</tr>
<tr>
<td valign="top">Read a page, find a detail or summarize the key points.</td>
<td valign="top">Navigate, click controls and fill fields with a model that supports tool calling.</td>
<td valign="top">Inspect page structure and console errors to diagnose a layout issue.</td>
</tr>
</table>

## What gets masked?

In this fictional example, the text filter replaces an email, a phone number and a password. The subject of the message, **Weekend reading group**, remains readable. The preview runs locally without sending a model request.

![The sample input beside the filtered text, with three values masked and the topic intact](screenshots/agentx-after.png)

<details>
<summary><strong>See the original sample before filtering</strong></summary>

![Fictional contact fields and an empty output panel before the local filter runs](screenshots/agentx-before.png)

</details>

The extension also inspects captured screenshots locally before preparing them for a model. If screenshot inspection or masking fails, it withholds the image. Pattern matching can miss unusual formats. In cloud mode, your prompt and selected context go to the configured provider.

## Choose a model

| Connection | Options | What you need |
| --- | --- | --- |
| Local | Ollama or LM Studio | A running server and the model ID it exposes |
| Cloud | Gemini, OpenAI, OpenRouter or a compatible HTTPS endpoint | A model ID and the provider’s API key |

Screenshot understanding requires a vision-capable model. Browser actions require tool calling. You can check the [setup FAQ](https://agentx-itsyouradi.netlify.app/#faq) before choosing a provider.

## Watch the walkthrough

[Play the full video](https://agentx-itsyouradi.netlify.app/#demo) or jump to a chapter.

| Time | Chapter |
| --- | --- |
| [00:06](https://agentx-itsyouradi.netlify.app/assets/showcase.mp4#t=6.5) | Open the Chrome side panel |
| [00:15](https://agentx-itsyouradi.netlify.app/assets/showcase.mp4#t=15) | Compare Ask, Act and Dev |
| [00:29](https://agentx-itsyouradi.netlify.app/assets/showcase.mp4#t=29) | Follow the local text filter |
| [00:44](https://agentx-itsyouradi.netlify.app/assets/showcase.mp4#t=44) | See how screenshot masking works |
| [00:53](https://agentx-itsyouradi.netlify.app/assets/showcase.mp4#t=53) | Compare local and cloud connections |

<details>
<summary><strong>View the product website on a phone</strong></summary>

<p align="center"><a href="screenshots/mobile.png"><img width="310" src="screenshots/mobile.png" alt="The agentX website in dark mode on a narrow screen"></a></p>

This is the mobile view of the product website. The extension runs in desktop Chrome.

</details>

## Availability

The website, video and screenshots are public. Installing the extension requires access to the private source repository. Authorized users can open **Get AgentX** on the [product website](https://agentx-itsyouradi.netlify.app/), extract the archive, then choose **Load unpacked** in Chrome’s extension developer mode and select the extracted Chrome extension folder.

Video music by [Sascha Ende](https://ende.app/en), *Happy Beats / Business Moves Vol. 12*, trimmed and faded under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sound effects by [Kenney](https://kenney.nl/), CC0.
