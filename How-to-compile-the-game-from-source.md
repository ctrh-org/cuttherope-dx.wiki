This guide explains how to build *Cut the Rope: DX* from the source code.

You will download the source code, install the required tools, and build the game.

You do not need experience with .NET or GitHub.

> [!NOTE]
> We do not support custom builds.
>
> We provide support only for official builds from [GitHub Releases](https://github.com/yell0wsuit/cuttherope-dx/releases).

## Prerequisites

Before you start, make sure that you have the following items:

- At least **10 GB** of free storage.
- At least **30 minutes** to complete the procedure.
- [GitHub Desktop](https://desktop.github.com/download/).
- The [.NET SDK](https://dotnet.microsoft.com/en-us/download).

> [!Important]
> The repository can require a newer .NET SDK than the version on your computer.
> 
> Before you build the game, update the .NET SDK to the latest available version.

## Get the source code

1. Go to the [Cut the Rope: DX repository](https://github.com/yell0wsuit/cuttherope-dx/).

2. Select the green **Code** button.

3. Select **Open with GitHub Desktop**.

   <img width="50%" alt="Location of the Code button and Open with GitHub Desktop option" src="https://github.com/user-attachments/assets/450d84b6-1a83-479a-bb03-876ed408333a" />

4. If the browser asks for permission, select **Open**.

   <img width="50%" alt="Browser permission message" src="https://github.com/user-attachments/assets/a0e209fa-95c7-4e37-9999-8a7f69f380cd" />

5. In GitHub Desktop, select a folder for the repository.

6. Select **Clone**.

   <img width="50%" alt="Repository clone dialog" src="https://github.com/user-attachments/assets/495a19f3-3fef-43d5-a5ca-1879a4c7b1e4" />

7. Wait for GitHub Desktop to download the repository.

   The download time depends on your Internet connection.

   <img width="50%" alt="Repository download process" src="https://github.com/user-attachments/assets/cfcc891b-8999-4f3d-b209-d41c00881fc9" />

8. Make sure that GitHub Desktop shows the repository.

   <img width="55%" alt="Downloaded repository in GitHub Desktop" src="https://github.com/user-attachments/assets/7a63cc23-1700-45fb-adbd-18f18e9751f2" />

## Build the game

1. In GitHub Desktop, right-click **Current repository**.

2. Select the applicable terminal option:

   - On Windows, select **Open in Command Prompt** or **Open in Terminal**.
   - On macOS, select **Open in Terminal**.

   <img width="50%" alt="Location of the terminal option" src="https://github.com/user-attachments/assets/0631378f-f233-461a-b5ab-9974397fc41c" />

3. In the terminal, enter these commands, one at a time:

   ```bash
   dotnet workload install wasm-tools
   dotnet build
   ```

4. Wait for the build process to finish.

5. Make sure that the terminal shows **Build succeeded**.

   The first build can take more time than later builds.

   <img width="50%" alt="Successful build in the terminal" src="https://github.com/user-attachments/assets/1e693f95-657e-43db-bca5-2b032ecc8467" />

6. Return to GitHub Desktop.

7. Right-click **Current repository**.

8. Select the applicable folder option:

   * On Windows, select **Show in Explorer**.
   * On macOS, select **Reveal in Finder**.

9. Open these folders in the specified order:

   ```text
   src > CutTheRopeDX.Desktop > bin > Debug > net10.0
   ```

10. Run the **CutTheRope-DX** executable.

## Test features in development

Features in development can contain errors or incomplete functions.

1. In GitHub Desktop, select **Current branch**.

2. Select a branch from **Recent branches** or **Other branches**.

   <img width="50%" alt="Branch selection in GitHub Desktop" src="https://github.com/user-attachments/assets/67a7606f-236f-4704-bc85-8c8a54030622" />

3. Wait for GitHub Desktop to change the branch.

4. Complete the steps in the **Build the game** section.

## Update the source code

When updates are available, GitHub Desktop changes **Fetch origin** to **Pull origin**.

Select **Pull origin** to download the updates.

To check for updates manually, select **Fetch origin**.