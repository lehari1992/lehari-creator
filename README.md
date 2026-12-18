<div align="center">

# LeHari Creator 1.0

**One install · 11 creative commands · Your own creative direction**

[**Download LeHari Creator 1.0**](https://github.com/lehari1992/lehari-creator/raw/refs/heads/main/LeHari-Creator.zip) · [**Visual guide / Vizuelni vodič**](https://lehari1992.github.io/lehari-creator/) · [How to install](#install-once) · [Crnogorski](#kako-da-počneš)

![LeHari Creator with real examples from Haris Memić's reels](creator-cover.jpg)

</div>

One free collection for creators who want to go from footage, voice notes and ideas to polished videos, motion graphics and Instagram slides. Choose a style with a simple command. Each workflow includes what to attach, how to plan the edit and how to check the finished output.

## Explore all 11 styles

<table>
<tr>
<td width="50%" valign="top"><img src="graphite.jpg" alt="Graphite preview" width="100%"><h3>Graphite · <code>$graphite</code></h3><p>Grey graph-paper cards, red caption emphasis and animated 3D-style objects.</p><p><b>Try</b> <code>$graphite Edit this clip as a 30-second educational Reel and highlight the key phrase.</code></p></td>
<td width="50%" valign="top"><img src="lightbox.jpg" alt="Lightbox preview" width="100%"><h3>Lightbox · <code>$lightbox</code></h3><p>Full-color speaker with large typography, objects and footage flowing behind the subject.</p><p><b>Try</b> <code>$lightbox Make a 45-second Reel with words appearing behind me and three visual inserts.</code></p></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="eclipse.jpg" alt="Eclipse preview" width="100%"><h3>Eclipse · <code>$eclipse</code></h3><p>Black-and-white visual metaphors, red discs, cut-outs and strong kinetic type.</p><p><b>Try</b> <code>$eclipse Edit this speaking clip with cinematic red accents and a final eclipse.</code></p></td>
<td width="50%" valign="top"><img src="cortex.jpg" alt="Cortex preview" width="100%"><h3>Cortex · <code>$cortex</code></h3><p>Tracked head opening, green glowing metaphors and bold on-screen explanations.</p><p><b>Try</b> <code>$cortex At the word “idea”, open my head and reveal glowing objects.</code></p></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="amethyst.jpg" alt="Amethyst preview" width="100%"><h3>Amethyst · <code>$amethyst</code></h3><p>Lavender kinetic posters, glass objects, voice-led scenes and optional face footage.</p><p><b>Try</b> <code>$amethyst Turn this voice note into a 25-second faceless Reel with purple motion posters.</code></p></td>
<td width="50%" valign="top"><img src="vlog-edits.jpg" alt="Vlog Edits preview" width="100%"><h3>Vlog Edits · <code>$vlog-edits</code></h3><p>Music-driven edits, beat cuts, moving windows, color treatment and a location title.</p><p><b>Try</b> <code>$vlog-edits Create an 18-second cinematic intro from these clips and my song.</code></p></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="canvas.jpg" alt="Canvas preview" width="100%"><h3>Canvas · <code>$canvas</code></h3><p>Paper cards, blue diagrams, photographs and animated comparisons timed to speech.</p><p><b>Try</b> <code>$canvas Make a YouTube explainer and illustrate the three key steps with diagrams.</code></p></td>
<td width="50%" valign="top"><img src="carousel.jpg" alt="Carousel preview" width="100%"><h3>Carousel · <code>$carousel</code></h3><p>A sequence of readable 1080 × 1350 images with typography, photographs or charts.</p><p><b>Try</b> <code>$carousel Create seven Instagram slides about getting your first customer.</code></p></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="vox-explainer.jpg" alt="Vox Explainer preview" width="100%"><h3>Vox Explainer · <code>$vox-explainer</code></h3><p>Research, sourced narration, paper-collage storyboard and assembly of supplied clips.</p><p><b>Try</b> <code>$vox-explainer Research this topic and prepare a 30-second documentary chapter with a shot list.</code></p></td>
<td width="50%" valign="top"><img src="gym-edits.jpg" alt="Gym Edits preview" width="100%"><h3>Gym Edits · <code>$gym-edits</code></h3><p>Workout footage, a bold red word, person cut-outs, silhouette flashes and music-driven cuts.</p><p><b>Try</b> <code>$gym-edits Turn my workout clips and chosen track into a 24-second vertical gym edit.</code></p></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="viral-motion-graphics.jpg" alt="Viral Motion Graphics preview" width="100%"><h3>Viral Motion Graphics · <code>$viral-motion-graphics</code></h3><p>Showreels, timed lyrics and animated stories with original motion and procedural sound cues.</p><p><b>Try</b> <code>$viral-motion-graphics Create a 15-second kinetic typography showreel in charcoal and orange.</code></p></td>
<td width="50%" valign="top"><h3>Combine your styles</h3><p>Use one recording for a long explainer, a short Reel and a carousel.</p><code>$canvas ... $graphite ... $carousel ...</code></td>
</tr>
</table>

The Graphite, Lightbox, Cortex and Eclipse examples are actual frames from Haris Memić’s edited Reels. Other illustrations are labeled local test frames or storyboard examples.

## Install once

| Environment | How to start |
| --- | --- |
| Codex on desktop / CLI | Extract the ZIP. Run `Instaliraj.command` on Mac or `Instaliraj.cmd` on Windows. On Linux run `python3 install.py` from the extracted skill folder. Then enter `$lehari-creator` or any of the eleven shortcuts. |
| Claude Code | Same installer. Choose `--target claude` if you want only Claude Code. Enter `/lehari-creator` or `/carousel` and your brief. |
| ChatGPT or Claude with custom skills | Upload the ZIP if your account supports skill uploads. Select LeHari Creator and type a dollar command in your prompt. Full export depends on tools enabled by your host. |
| Other AI assistants | Use the supplied Agent Skills folder or attach the relevant instructions. For actual media export, the assistant must be able to run the media tools. |

Local setup needs Python 3.10+ (3.12 recommended), Node, FFmpeg and additional libraries and models. The installer checks and prepares the shared toolchain. Downloads may be several gigabytes. `python3 install.py --offline` installs the instructions and shortcuts only. Run `python3 scripts/studio.py doctor` to check tools, or `python3 install.py --media-only` to finish the media setup.

After installation open **Koji_stil.html** or use the main skill command to see the menu. Copy one example and add your own recording or topic. Local tools do not require paid APIs for the included core workflows. New AI-generated footage, music or voice can require separate tools, rights, compute or credits. Do not upload private material to a third-party service without approval.

## Kako da počneš

1. **[Preuzmi ZIP](https://github.com/lehari1992/lehari-creator/raw/refs/heads/main/LeHari-Creator.zip)** i instaliraj jedan paket.
2. Upiši `$lehari-creator` u Codexu ili `/lehari-creator` u Claude Code-u. U ChatGPT-u, ako imaš Skills, izaberi LeHari Creator.
3. Pogledaj vodič i odaberi stil. U jednoj poruci možeš kombinovati `$canvas`, `$graphite` i `$carousel`.

**[Otvori interaktivni vizuelni vodič](https://lehari1992.github.io/lehari-creator/)** za svih 11 komandi, primjere koji se kopiraju jednim klikom i izbor platforme.

## Credits and usage

Seven included editing engines are adapted from Final Phase's MIT-licensed editions. Their license and third-party notices are preserved inside the package. Gym includes newly synthesized sound effects. Canvas, Carousel, Vox Explainer and Viral Motion Graphics use separate portable workflows and code. The portable motion renderer includes kinetic typography, scene animation and supplied audio with generated sound accents. Original external music-generation tools and paid integrations are not bundled. The actual Reel screenshots belong to the author of those videos. They are shown for illustration, not supplied as stock footage.

**Version 1.0** · 11 workflows · Read the included setup guide and individual licenses before use.
