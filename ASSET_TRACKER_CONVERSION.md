# Convert textures in VR Asset Tracker

Select the maps, click Convert, and the tracker creates PNGs and updates the scene links.

| Where you start | What to select | What to click |
| --- | --- | --- |
| Audit > TIFF / TX / TIF | Tick the visible textures you want | Convert to PNG |
| Assets, in Details or Thumbnail view | Highlight one or more rows | Right-click a highlighted row and choose Convert images |

## Where the PNGs go

If Maps Folder contains a path, the PNGs go there. If it is empty, each PNG goes beside its own source texture. This works for an unsaved scene too. You can start with Quick audit. Conversion proceeds without a folder picker or confirmation.

The supported inputs are available .tif, .tiff and .tx files. The original files stay on disk. If a PNG name is taken, the tracker uses a numbered name. A writable destination is needed.

## How to check the result

Check the completion count and the texture path in the scene. For example, a selected floor.tif becomes floor.png with an absolute path. Save the .max file to keep the new links. If fewer files were converted than expected, open Log. Check whether the source was found, the destination is writable, and the scene still contains the texture link.

## How conversion works

Both controls use the same conversion and relinking code. The tracker checks current references and looks up selected textures that have no usable cached references. It creates PNGs, checks that the scene and original links still match, updates matching map properties and reads them back. If a property update fails, it attempts to restore that texture's previous links. Files already written can remain on disk.
