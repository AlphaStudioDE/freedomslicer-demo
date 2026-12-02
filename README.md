<p align="center">
  <img src="media/desktop-0.0.35/freedomslicer.png" alt="FreedomSlicer’s blue origami bird logo" width="720">
</p>

# FreedomSlicer — One to rule them all

**One workspace. Your choice of slicing engine, printer, and tools.**

I built FreedomSlicer because I wanted to work with different printers and slicing engines without switching apps every time. Pick your **slicing engine**, **printer**, and **print profile**. Then do the rest in one place, from arranging the model to inspecting toolpaths and exporting G-code.

This is what modularity gives you. Each engine can bring its own profiles, settings, and tools. If your favorite slicer is missing, its developer or someone in the community can build an adapter using the same SDK and module system as the existing integrations. Adding a new engine, printer, or way of working can start with one module.

**[Download FreedomSlicer 0.0.35 for Windows x64](https://github.com/AlphaStudioDE/freedomslicer-demo/releases/download/v0.0.35/FreedomSlicer-Windows-x64-0.0.35-Setup.exe)** · [Release notes](https://github.com/AlphaStudioDE/freedomslicer-demo/releases/tag/v0.0.35) · [Try FreedomSlicer Lite in your browser](https://alphastudiode.github.io/freedomslicer-demo/)

![FreedomSlicer 0.0.35 with its origami bird model and vertical tool palette](media/desktop-0.0.35/workspace.png)

## Snapmaker Orca in action

**Snapmaker Orca is our most complete integration today.** Choose a printer and one of its bundled profiles, adjust settings for the whole plate or a single object, assign filaments, slice, and inspect the toolpaths layer by layer. On the **Snapmaker U1**, we’ve tested the whole LAN workflow from a model to a physical print.

The Snapmaker account page opens in its own FreedomSlicer window while **Snapmaker Control** runs in the background. The connections list labels printers by **LAN** or **Snapmaker Cloud**. **U1 Command Center** is an optional module for viewing the camera and controlling the printer. The Store also offers **PrusaSlicer 2** with bundled profiles. [Snapmaker Orca module release](https://github.com/AlphaStudioDE/freedomslicer-demo/releases/tag/snapmaker-orca-0.2.30-rc.16)

![Layer and toolpath preview of a cube sliced with the Snapmaker Orca engine](media/desktop-0.0.35/snapmaker-orca-preview.png)

## A built-in Store for independent developers

Open **Store** and download the modules you need for free. It’s a place for the modules I build and for work by independent developers. To share a module, get the **Developer Kit** from the Store, upload your package to **GitHub Releases**, and submit that version for review. Once approved, people can find and install it right inside FreedomSlicer.

![The official FreedomSlicer Store showing the available modules](media/desktop-0.0.35/store-catalog.png)

## Laser Studio takes the workspace beyond 3D printing

**Laser Studio** shows how far you can take the idea. It adds a dedicated laser engraving workspace where you can edit artwork and text, lay out a batch of parts, and preview or simulate the toolpaths. The **0.103.1** module has its own GitHub release. Availability in FreedomSlicer depends on publication in the Store. [Laser Studio module release](https://github.com/AlphaStudioDE/LaserStudio/releases/tag/laser-module-v0.103.1)

![Laser Studio previewing the engraving toolpaths for a batch of six parts](media/desktop-0.0.35/laser-studio.png)

If there’s a tool you wish your slicer had, you can build it as a module. **What FreedomSlicer can become is limited only by the imagination of the people who build for it.**

## Getting started

1. Install FreedomSlicer on **Windows x64** and open **Store**.
2. Install **Snapmaker Orca** or **PrusaSlicer 2**, then restart FreedomSlicer.
3. Choose your engine, printer, and print profile. Import a model, click **Slice**, and inspect the toolpaths in **Preview**.

## License

FreedomSlicer and its original assets are proprietary. The public installer contains the desktop runtime. This repository hosts releases, the browser demo, and the public Developer Kit. Third-party components retain their own licenses. [FreedomSlicer license](LICENSE.txt)
