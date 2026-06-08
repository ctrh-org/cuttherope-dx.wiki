The TexturePacker JSON atlas format, introduced in [PR #10](https://github.com/yell0wsuit/cuttherope-dx/pull/10), is a newer and improved format that makes sprite modding easier compared to the former custom XML format. The game’s parser automatically extracts sprite frame coordinates from the JSON metadata.

This guide will walk you through editing existing sprites and adding your own sprites to the game.

## File structure

Each TexturePacker texture requires two files in the `content/images/` directory:

```text
content/images
├── my_texture.json      # TexturePacker metadata (frame coordinates)
└── my_texture.png       # PNG
```

## Editing a spritesheet

### Extract the quads

1. Download [Free Tex Packer](https://github.com/odrick/free-tex-packer/releases/latest) and follow the on-screen instructions to install it.  
  We recommend choosing the "Just me" option, as it installs the application to a portable folder for easier removal later.

2. Click *Tool* > *Split sheet*.

<img width="267" height="101" alt="image" src="https://github.com/user-attachments/assets/a4dec54a-1747-47a0-a90d-3d44e84222b9" />

3. Place the PNG file in the “Texture” section, and its corresponding JSON file in the “Data file” section.

<img width="50%" alt="Sprite sheet split" src="https://github.com/user-attachments/assets/967b4430-d770-490a-8e56-44b1c4fed2f3" />

4. Click the “Split” button, then select a destination folder for the extracted sprites.

<img width="30%" alt="Extracted quads" src="https://github.com/user-attachments/assets/d85dbb99-eeef-48be-bab8-d2de5a953f9b" />

5. Close the split dialog.

### Edit the quads

Edit the quads as you please. This step depends on your artistic skills.

### Pack the edited quads

1. After editing, repack the sprites by dragging them into the left panel.

<img width="60%" alt="Sprite packing" src="https://github.com/user-attachments/assets/f84dcb0d-3e46-438f-a868-5e4e4f2af0b9" />

On the right panel, set the texture name to match the spritesheet you want to replace. For example, if you are editing `char_animations.png`, enter `char_animations` as the texture name (no extension). Then click the **"Export"** button.

The exported files will use the same name (for example, `char_animations.json` and `char_animations.png`). The JSON file contains the atlas data, while the PNG file contains the packed sprite sheet.

> [!NOTE]
>
> Make sure to uncheck the **"Allow rotation"** option. *DX* currently does not support rotated sprites.

2. Move the generated PNG file and its corresponding JSON file into `content/images/`.

## Adding a new texture

### Make your own sprites

Create your own sprites first. Again, this step depends on your artistic skills.

After creating the sprites, pack them by following the steps in the “Pack the edited quads” section.

### Add resource name constant

For image/texture, add a new constant to `Resources.Img` class in `Resources.cs`.

```csharp
public static class Resources
{
    public static class Img
    {
        // ... existing constants ...
        public const string MyNewTexture = "my_new_texture";
    }
}
```

> [!WARNING]
>
> - The string constant value must match your JSON and PNG filenames (`my_new_texture.json` + `my_new_texture.png`) without extension.
> - Use the constant `Resources.Img.MyNewTexture` throughout your code.

### Register the file in `content.mgcb`

Add the following in `content.mgcb`:

```
#begin images/my_new_texture.png
/importer:TextureImporter
/processor:TextureProcessor
/processorParam:ColorKeyColor=255,0,255,255
/processorParam:ColorKeyEnabled=False
/processorParam:GenerateMipmaps=False
/processorParam:PremultiplyAlpha=True
/processorParam:ResizeToPowerOfTwo=False
/processorParam:MakeSquare=False
/processorParam:TextureFormat=Color
/build:images/my_new_texture.png
```

Replace `my_new_texture.png` with your actual filename.

## Troubleshooting

### "texture not found: my_texture"

- **Cause:** JSON exists but XNB is missing or named incorrectly
- **Fix:** Ensure you have added your sprite in `content.mgcb` and `Resources.cs`

### "TexturePacker atlas is missing the frames block"

- **Cause:** JSON format is invalid or unrecognized
- **Fix:** Verify the JSON file is valid. You can use a JSON linter to check syntax.

### Sprite displays but coordinates are wrong

- **Cause:** Frame coordinates in JSON don't match actual sprite sheet
- **Fix:**
  - Re-export with correct sprite sheet alignment
  - Make sure the sprite is not rotated
  - Make sure you reference the correct quad index (0-X)

### Frames are in wrong order

- **Cause:** You don't set the sprite filename in alphabetical order before packing
- **Fix:** Update the names, or manually reference the quad index
