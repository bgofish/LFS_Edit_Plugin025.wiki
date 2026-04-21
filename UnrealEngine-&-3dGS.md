Not Completed - if cell is empty it means  still to do 
 
| **Plugin Name** | Source / Developer | Cost | UE Version | SourceCode | FileType | Packaging |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [**NanoGS**](https://github.com/TimChen1383/NanoGaussianSplatting) | TimChen1383 | Free | |[YES](https://github.com/TimChen1383/NanoGaussianSplatting) |ply | Packaging (2) |
| [**Postshot**](https://jawset.com) | Jawset | Paid | 5.5,5.6,5.7 | no| psht (3d/4d)| Problematic (3) |
| [**Luma AI**](https://lumaai.notion.site/Luma-Unreal-Engine-Plugin-0-41-8005919d93444c008982346185e933a1) | Marketplace | Free | | [YES](https://storage.googleapis.com/cdn-luma.com/public/resources/UnrealEngine/marketplace_plugins/LumaAI_2023_25_12_marketplace_5.0.zip) | ply|  |
| [**MLSLabs**](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE) | mlslabs | Free/Paid | |  [YES](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE) | ply (3d/4d|  |
| [**Volinga**](https://web.volinga.ai/#VolingaPlugin) | Volinga.ai | Paid | | | |  |
| [**SplatRenderer**]( https://github.com/DazaiStudio/SplatRenderer-UEPlugin) | DazaiStudio | Free | | | | |
| [**UnrealSplat**](https://github.com/JI20/unreal-splat) | JI20 | Free | | | | |
| [**UEGS**](https://www.fab.com/listings/f1b149e9-7f55-4bad-87ff-29ae227942b5) | [YHK-UEPlugins](https://youtu.be/4xTEyz9bx5E) | pay | | |  | |
| [**Xverse**](https://github.com) | Xverse | Free | | | ply | |
| [Akiya](https://www.fab.com/listings/43088b82-e55a-4ea8-a453-f0774f10d5a2) | [Akiya Research Institute](https://vrlab.akiya-souken.co.jp/en/products/threedgaussianplugin/) | pay |

(1) Where source code is available then we can make edits to the code & recompile (VS2022 needed) - I have already added opacity & splat size to the sequencer 

(2) Needs a bit of 'tweaking' won't do it with out some tweaks & customization

(3) Postshot  & UE plugin needs to be on the computer to run

<html>
<body>
<!--StartFragment--><html><head></head><body><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;">Here is the comparative table and a resources section with the relevant links, formatted for a <span style="font-weight: bold;">GitHub wiki</span>.</div><h2 style="font-size: 20px; font-weight: 600;" role="heading">Unreal Engine Gaussian Splatting Plugins Comparison</h2>
Plugin Name | Source / Developer | Cost (€) | UE Version | Source Code | File Type | Packaging | Key Features
-- | -- | -- | -- | -- | -- | -- | --
NanoGS | TimChen1383 | Free | 5.3+ | YES | .ply | Yes | Nanite-style LOD clusters for massive datasets; high VRAM efficiency.
Postshot | Jawset | ~€17/mo | 5.2 - 5.5 | no | .ply, .psht | Problematic | In-engine training; local reconstruction with live preview; After Effects support.
Luma AI | Marketplace | Free | 5.0 - 5.5 | YES | .ply, .luma | Yes | Experimental relighting; drag-and-drop workflow; Niagara-based rendering.
MLSLabs | MLSLabs | Free/Paid | 5.3, 5.4 | YES | .ply (3d/4d) | Yes | 4D Volumetric video support; high-performance playback for dynamic scenes.
Volinga | Volinga.ai | ~€10/mo | 5.1 - 5.4 | no | .ply, .vlg | Yes (Pro) | Pro relighting leader; HDR/ACES support; NVOL proprietary format for speed.
SplatRenderer | DazaiStudio | Free | 5.3, 5.4 | YES | .ply, .gsd | Yes | Cinematic focus; full Level Sequencer integration for keyframing attributes.
UnrealSplat | JI20 | Free | 5.3+ | YES | .ply | Yes | Lightweight; uses standard Niagara workflows; ideal for simple integrations.
UEGS | YHK-UEPlugins | €19 - €45 | 5.3, 5.4 | no | .ply | Yes | Octree optimization; no particle count limits; automatic collision generation.
Xverse | Xverse | Free | 5.3+ | no | .ply | Yes | Scalable hybrid rendering; designed for large-scale environment management.
Akiya | Akiya Research | Paid | 5.4+ | no | .ply | Limited | High-end research tools; advanced editing suites for complex GS data.

<hr style="display: block; height: 1px; border: 0; border-top: 1px solid #dcdfe5;"><h2 style="font-size: 20px; font-weight: 600;" role="heading">🔗 Resources &amp; Documentation</h2><h2 style="font-size: 16px; font-weight: 700;" role="heading"><span style="font-weight: bold;">Open Source &amp; Marketplace Plugins</span></h2><div><div></div><ul><li><span style="font-weight: bold;"><a href="https://github.com/TimChen1383/NanoGaussianSplatting">NanoGS (GitHub)</a>:</span> High-performance Nanite-style rendering.</li><li><span style="font-weight: bold;">Luma AI (Fab/Marketplace):</span> official Luma AI integration for Unreal Engine.</li><li><span style="font-weight: bold;"><a href="https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE">MLSLabsRenderer (GitHub)</a>:</span> Specialized in 3DGS and 4D dynamic volumetric video.</li><li><span style="font-weight: bold;"><a href="https://github.com/DazaiStudio/SplatRenderer-UEPlugin">SplatRenderer (GitHub)</a>:</span> Focused on cinematic control and Sequencer integration.</li><li><span style="font-weight: bold;"><a href="https://github.com/JI20/unreal-splat">UnrealSplat (GitHub)</a>:</span> Niagara-powered rendering for up to 2 million splats.</li><li><span style="font-weight: bold;"><a href="https://github.com/YHK-UEPlugins-Public/018_UEGaussianSplatting_Public">UEGS (Public Beta GitHub)</a>:</span> Custom rendering component with octree optimization.</li><li><span style="font-weight: bold;"><a href="https://github.com/xverse-engine/XScene-UEPlugin">Xverse (GitHub)</a>:</span> Scalable rendering for large-scale environments. [1, 2, 3, 4, 5, 6, 7] </li></ul></div><h2 style="font-size: 16px; font-weight: 700;" role="heading"><span style="font-weight: bold;">Professional Suites</span></h2><div><div></div><ul><li><span style="font-weight: bold;"><a href="https://www.jawset.com/">Postshot (Jawset)</a>:</span> Full software for local training and UE integration.</li><li><span style="font-weight: bold;"><a href="https://web.volinga.ai/">Volinga AI</a>:</span> Professional-grade suite for virtual production. [8, 9, 10] </li></ul></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;">Would you like help with a <span style="font-weight: bold;">specific installation guide</span> for any of these GitHub-hosted plugins?</div><div><br><div>[1] <a href="https://github.com/TimChen1383/NanoGaussianSplatting">https://github.com</a></div><div>[2] <a href="https://www.fab.com/listings/b52460e0-3ace-465e-a378-495a5531e318">https://www.fab.com</a></div><div>[3] <a href="https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE">https://github.com</a></div><div>[4] <a href="https://www.reddit.com/r/UnrealEngine5/comments/1rgpvg8/free_plugin_how_to_use_mlslabsrenderer_3d/#:~:text=Gaussian%20Splatting%20%283DGS%29%20and%20dynamic%204D%20Gaussian%20Splatting%20%284DGS%29.">https://www.reddit.com</a></div><div>[5] <a href="https://github.com/JI20/unreal-splat">https://github.com</a></div><div>[6] <a href="https://github.com/YHK-UEPlugins-Public/018_UEGaussianSplatting_Public">https://github.com</a></div><div>[7] <a href="https://github.com/xverse-engine/XScene-UEPlugin#:~:text=A%20Unreal%20Engine%205%20%28UE5%29%20based%20plugin,rendering%20of%20Guassian%20Splatting%20model.%20%2D%20xverse%2Dengine/XScene%2DUEPlugin.">https://github.com</a></div><div>[8] <a href="https://web.volinga.ai/#:~:text=Volinga%20enables%20studios%20to%20transform%20real%2Dworld%20photos,plugins%20for%20Unreal%20Engine%2C%20Disguise%2C%20and%20more.">https://web.volinga.ai</a></div><div>[9] <a href="https://www.jawset.com/">https://www.jawset.com</a></div><div>[10] <a href="https://volinga.ai/docs/index.html">https://volinga.ai</a></div></div><div></div><div></div></body></html><!--EndFragment-->
</body>
</html>Here is the comparative table and a resources section with the relevant links, formatted for a GitHub wiki.
## Unreal Engine Gaussian Splatting Plugins Comparison

| Plugin Name | Source / Developer | Cost (€) | UE Version | Source Code | File Type | Packaging | Key Features |
|---|---|---|---|---|---|---|---|
| NanoGS | TimChen1383 | Free | 5.3+ | YES | .ply | Yes | Nanite-style LOD clusters for massive datasets; high VRAM efficiency. |
| Postshot | Jawset | ~€17/mo | 5.2 - 5.5 | no | .ply, .psht | Problematic | In-engine training; local reconstruction with live preview; After Effects support. |
| Luma AI | Marketplace | Free | 5.0 - 5.5 | YES | .ply, .luma | Yes | Experimental relighting; drag-and-drop workflow; Niagara-based rendering. |
| MLSLabs | MLSLabs | Free/Paid | 5.3, 5.4 | YES | .ply (3d/4d) | Yes | 4D Volumetric video support; high-performance playback for dynamic scenes. |
| Volinga | Volinga.ai | ~€10/mo | 5.1 - 5.4 | no | .ply, .vlg | Yes (Pro) | Pro relighting leader; HDR/ACES support; NVOL proprietary format for speed. |
| SplatRenderer | DazaiStudio | Free | 5.3, 5.4 | YES | .ply, .gsd | Yes | Cinematic focus; full Level Sequencer integration for keyframing attributes. |
| UnrealSplat | JI20 | Free | 5.3+ | YES | .ply | Yes | Lightweight; uses standard Niagara workflows; ideal for simple integrations. |
| UEGS | YHK-UEPlugins | €19 - €45 | 5.3, 5.4 | no | .ply | Yes | Octree optimization; no particle count limits; automatic collision generation. |
| Xverse | Xverse | Free | 5.3+ | no | .ply | Yes | Scalable hybrid rendering; designed for large-scale environment management. |
| Akiya | Akiya Research | Paid | 5.4+ | no | .ply | Limited | High-end research tools; advanced editing suites for complex GS data. |

------------------------------
## 🔗 Resources & Documentation## Open Source & Marketplace Plugins

* [[NanoGS (GitHub)](https://github.com/TimChen1383/NanoGaussianSplatting)](https://github.com/TimChen1383/NanoGaussianSplatting): High-performance Nanite-style rendering.
* Luma AI (Fab/Marketplace): official Luma AI integration for Unreal Engine.
* [[MLSLabsRenderer (GitHub)](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE)](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE): Specialized in 3DGS and 4D dynamic volumetric video.
* [[SplatRenderer (GitHub)](https://github.com/DazaiStudio/SplatRenderer-UEPlugin)](https://github.com/DazaiStudio/SplatRenderer-UEPlugin): Focused on cinematic control and Sequencer integration.
* [[UnrealSplat (GitHub)](https://github.com/JI20/unreal-splat)](https://github.com/JI20/unreal-splat): Niagara-powered rendering for up to 2 million splats.
* [[UEGS (Public Beta GitHub)](https://github.com/YHK-UEPlugins-Public/018_UEGaussianSplatting_Public)](https://github.com/YHK-UEPlugins-Public/018_UEGaussianSplatting_Public): Custom rendering component with octree optimization.
* [[Xverse (GitHub)](https://github.com/xverse-engine/XScene-UEPlugin)](https://github.com/xverse-engine/XScene-UEPlugin): Scalable rendering for large-scale environments. [1, 2, 3, 4, 5, 6, 7] 

## Professional Suites

* [[Postshot (Jawset)](https://www.jawset.com/)](https://www.jawset.com/): Full software for local training and UE integration.
* [[Volinga AI](https://web.volinga.ai/)](https://web.volinga.ai/): Professional-grade suite for virtual production. [8, 9, 10] 

Would you like help with a specific installation guide for any of these GitHub-hosted plugins?

[1] [[https://github.com](https://github.com/TimChen1383/NanoGaussianSplatting)](https://github.com/TimChen1383/NanoGaussianSplatting)
[2] [[https://www.fab.com](https://www.fab.com/listings/b52460e0-3ace-465e-a378-495a5531e318)](https://www.fab.com/listings/b52460e0-3ace-465e-a378-495a5531e318)
[3] [[https://github.com](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE)](https://github.com/mlslabs/MLSLabsGaussianSplattingRenderer-UE)
[4] [[https://www.reddit.com](https://www.reddit.com/r/UnrealEngine5/comments/1rgpvg8/free_plugin_how_to_use_mlslabsrenderer_3d/#:~:text=Gaussian%20Splatting%20%283DGS%29%20and%20dynamic%204D%20Gaussian%20Splatting%20%284DGS%29.)](https://www.reddit.com/r/UnrealEngine5/comments/1rgpvg8/free_plugin_how_to_use_mlslabsrenderer_3d/#:~:text=Gaussian%20Splatting%20%283DGS%29%20and%20dynamic%204D%20Gaussian%20Splatting%20%284DGS%29.)
[5] [[https://github.com](https://github.com/JI20/unreal-splat)](https://github.com/JI20/unreal-splat)
[6] [[https://github.com](https://github.com/YHK-UEPlugins-Public/018_UEGaussianSplatting_Public)](https://github.com/YHK-UEPlugins-Public/018_UEGaussianSplatting_Public)
[7] [[https://github.com](https://github.com/xverse-engine/XScene-UEPlugin#:~:text=A%20Unreal%20Engine%205%20%28UE5%29%20based%20plugin,rendering%20of%20Guassian%20Splatting%20model.%20%2D%20xverse%2Dengine/XScene%2DUEPlugin.)](https://github.com/xverse-engine/XScene-UEPlugin#:~:text=A%20Unreal%20Engine%205%20%28UE5%29%20based%20plugin,rendering%20of%20Guassian%20Splatting%20model.%20%2D%20xverse%2Dengine/XScene%2DUEPlugin.)
[8] [[https://web.volinga.ai](https://web.volinga.ai/#:~:text=Volinga%20enables%20studios%20to%20transform%20real%2Dworld%20photos,plugins%20for%20Unreal%20Engine%2C%20Disguise%2C%20and%20more.)](https://web.volinga.ai/#:~:text=Volinga%20enables%20studios%20to%20transform%20real%2Dworld%20photos,plugins%20for%20Unreal%20Engine%2C%20Disguise%2C%20and%20more.)
[9] https://www.jawset.com/
[10] [[https://volinga.ai](https://volinga.ai/docs/index.html)](https://volinga.ai/docs/index.html)