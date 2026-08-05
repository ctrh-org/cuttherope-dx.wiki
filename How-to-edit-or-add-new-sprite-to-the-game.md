This guide explains how to edit an existing sprite sheet and add a new texture to the game.

## File structure

Each texture requires two files in the `content/images/` directory:

```text
content/images
├── my_texture.json      # Frame data
└── my_texture.png       # Sprite sheet
```

The PNG file contains the sprite sheet.

The JSON file contains the frame positions and sizes.

Both files must use the same filename before the extension.

## Edit an existing sprite sheet

### Extract the sprites

1. Download [Free Texture Packer](https://github.com/odrick/free-tex-packer/releases/latest).

2. Install *Free Texture Packer*.

3. During installation, select **Just me**.

   This option installs the application in a user folder and makes removal easier.

4. Start *Free Texture Packer*.

5. Select **Tool** > **Split sheet**.

<img width="267" height="101" alt="The Split sheet command in Free Texture Packer" src="https://github.com/user-attachments/assets/a4dec54a-1747-47a0-a90d-3d44e84222b9" />

6. Put the PNG file in the **Texture** field.

7. Put the related JSON file in the **Data file** field.

<img width="50%" alt="The texture and data file fields" src="https://github.com/user-attachments/assets/967b4430-d770-490a-8e56-44b1c4fed2f3" />

8. Select **Split**.

9. Select a destination directory for the extracted sprites.

<img width="30%" alt="Extracted sprites in the destination directory" src="https://github.com/user-attachments/assets/d85dbb99-eeef-48be-bab8-d2de5a953f9b" />

10. Close the **Split sheet** window.

### Edit the sprites

Edit the extracted sprites with an image editor.

Keep the required sprite sizes, transparent areas, and image quality.

### Pack the edited sprites

1. Start *Free Texture Packer*.

2. Drag the edited sprites into the left panel.

<img width="60%" alt="Sprites in the Free Texture Packer input panel" src="https://github.com/user-attachments/assets/f84dcb0d-3e46-438f-a868-5e4e4f2af0b9" />

3. Clear the **Allow rotation** option.

> [!WARNING]
>
> DX does not support rotated sprites.
>
> Rotated sprites can display with an incorrect position or direction.

4. Enter the original texture name in the texture name field.

   Do not include the filename extension.

   For example, enter `char_animations` for `char_animations.png`.

5. Select **Export**.

    *Free Texture Packer* creates a PNG file and a JSON file.

    For example:

    ```text
    char_animations.json
    char_animations.png
    ```

6. Move the generated PNG file to `content/images/`.

7. Move the generated JSON file to `content/images/`.

8. Replace the existing files when the operating system asks for confirmation.

## Add a new texture

### Create the sprites

1. Create the required sprites with an image editor.
2. Give each sprite a unique filename.
3. Pack the sprites with the procedure in [Pack the edited sprites](#pack-the-edited-sprites).
4. Move the generated PNG file to `content/images/`.
5. Move the generated JSON file to `content/images/`.

### Add the resource constant

1. Open `Resources.cs`.

2. Find the `Resources.Img` class.

3. Add a constant for the new texture:

    ```csharp
    public static class Resources
    {
        public static class Img
        {
            // Existing constants

            public const string MyNewTexture = "my_new_texture";
        }
    }
    ```

> [!WARNING]
>
> The constant value must match both texture filenames.
>
> Do not include the filename extension.
>
> For this example, use these filenames:
>
> ```text
> my_new_texture.json
> my_new_texture.png
> ```

4. Use `Resources.Img.MyNewTexture` when code refers to the texture.

## Troubleshooting

### The atlas is missing the frames block

Cause:

The JSON file has incorrect syntax or an unsupported structure.

Solution:

1. Open the JSON file.
2. Check the JSON syntax with a JSON validation tool, such as Visual Studio Code.
3. Correct all reported errors.
4. Export the texture again when the structure is incorrect.

### The sprite appears at an incorrect position

Cause:

The JSON frame data does not match the sprite sheet.

Solution:

1. Export the sprite sheet again.
2. Make sure that all sprites have the correct alignment.
3. Make sure that **Allow rotation** is clear.
4. Make sure that the code uses the correct frame index.

Frame indexes start at `0`.

### The frames appear in an incorrect order

Cause:

*Free Texture Packer* sorts sprite filenames alphabetically before packing them.

Solution:

1. Rename the sprite files in the required alphabetical order.
2. Pack the sprites again.

Alternatively, change the code to use the correct frame indexes.