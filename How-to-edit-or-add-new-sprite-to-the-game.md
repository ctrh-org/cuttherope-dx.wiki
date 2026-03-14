The project now supports **TexturePacker JSON atlases**. The parser automatically extracts sprite frame coordinates from the JSON metadata.

## File structure

Each TexturePacker texture requires two files in the `content/images/` directory:

```text
content/images
├── my_texture.json      # TexturePacker metadata (frame coordinates)
└── my_texture.png       # PNG
```

## Editing a sprite

### Extract the quads

1. Go to <https://free-tex-packer.com/app/>.

2. Click on the "Split sheet" button.
<img width="50%" alt="Split sheet button" src="https://github.com/user-attachments/assets/05cc06fa-cda2-4200-9aa6-0dc5bb3637f6" />

3. Put the PNG file in the "Texture" section, and its corresponding JSON in the "Data file" section.

<img width="50%" alt="Sprite sheet split" src="https://github.com/user-attachments/assets/967b4430-d770-490a-8e56-44b1c4fed2f3" />

4. Click the "Split" button. It will produce a zip file that contains the extracted quads. Extract it.

<img width="30%" alt="Extracted quads" src="https://github.com/user-attachments/assets/d85dbb99-eeef-48be-bab8-d2de5a953f9b" />

5. Edit the quads to your liking.

6. After editing, pack those sprites back by putting them in the left panel. Then click the "Export" button on the right. It will produce a ZIP file.

<img width="60%" alt="Sprite packing" src="https://github.com/user-attachments/assets/e1a924d3-03af-4568-88fc-87028b619641" />

7. Extract the ZIP file, and move the edited sprites with the corresponding JSON file to `content/images/`.

## Adding a new texture

### Export from TexturePacker

In TexturePacker:

1. Configure your sprite sheet
2. Go to **File → Publish** or **Export**
3. Select **JSON Array** format
4. Save as `my_texture.json`
5. Move both `my_texture.json` and `my_texture.png` to `content/` directory

You can also visit <https://free-tex-packer.com/app/> for packing sprites online.

> [!NOTE]
> Always remember to **uncheck** "Allow rotation" option in TexturePacker
> 
> <img width="50%" alt="Allow rotation option location" src="https://github.com/user-attachments/assets/decc8588-d2d0-421d-b1e3-25c033ea7242" />


**File naming is critical:** The JSON and XNB must share the same base name (e.g., `obj_candy_02.json` and `obj_candy_02.png`)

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
> - The string constant value must match your JSON and PNG filenames (`my_new_texture.json` + `my_new_texture.png`)
> - Use the constant `Resources.Img.MyNewTexture` throughout your code

### Register the file in `content.mgcb`

To make the PNG to be converted to XNB, add the following in `content.mgcb`:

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

Replace `my_new_texture.png` to your whatever the filename.

## Troubleshooting

### "texture not found: my_texture"

- **Cause:** JSON exists but XNB is missing or named incorrectly
- **Fix:** Ensure you have added your sprite in `content.mgcb` and `Resources.cs`

### "TexturePacker atlas is missing the frames block"

- **Cause:** JSON format is invalid or unrecognized
- **Fix:** Verify JSON is valid TexturePacker export; use JSON linter to check syntax

### Sprite displays but coordinates are wrong

- **Cause:** Frame coordinates in JSON don't match actual sprite sheet
- **Fix:**
  - Re-export from TexturePacker with correct sprite sheet alignment
  - Make sure the sprite is not rotated
  - Make sure you reference the correct quad index (0-X)

### Frames are in wrong order

- **Cause:** You don't set the sprite filename in alphabetical order before packing
- **Fix:** Update the names, or manually reference the quad index
