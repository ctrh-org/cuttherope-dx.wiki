This is a **beginner-friendly guide** to help you build *Cut the Rope: DX* from source.

It walks you through cloning the repository, setting up the required tools, and compiling the game step by step.

No prior experience with .NET or GitHub is required—just some patience and disk space 💾.

> [!NOTE]
> We do not provide support for custom builds. If you choose to build from source, you are on your own.
> 
> Support is only provided for **official builds** from **GitHub Releases**.

## Guides

### Prerequisites

- 💾 At least **5-10 GB** of free storage
- ⏳ **30+ minutes** of your time
- Install **GitHub Desktop**: <https://desktop.github.com/download/>
- Install the **.NET SDK**: <https://dotnet.microsoft.com/en-us/download>

### Getting the source code

- Go to the repository: <https://github.com/yell0wsuit/cuttherope-dx/>
- Click the green **“Code”** button, then select **“Open with GitHub Desktop”**.

    <img width="50%" alt="Code and Open with GitHub Desktop location" src="https://github.com/user-attachments/assets/450d84b6-1a83-479a-bb03-876ed408333a" />

- If your browser asks *“This site is trying to open GitHub Desktop”*, click **Open**.

    <img width="50%" alt="Browser prompt" src="https://github.com/user-attachments/assets/a0e209fa-95c7-4e37-9999-8a7f69f380cd" />

- GitHub Desktop will open and prompt you to choose a location to clone the repository.
  Select any folder you like, then click **Clone**.

    <img width="50%" alt="Clone dialog" src="https://github.com/user-attachments/assets/495a19f3-3fef-43d5-a5ca-1879a4c7b1e4" />

- The cloning process may take a while, depending on your Internet speed.

    <img width="50%" alt="Cloning process" src="https://github.com/user-attachments/assets/cfcc891b-8999-4f3d-b209-d41c00881fc9" />

- Once cloning is complete, you should see the repository listed in GitHub Desktop.

    <img width="55%" alt="Repository cloned" src="https://github.com/user-attachments/assets/7a63cc23-1700-45fb-adbd-18f18e9751f2" />

### Compiling the game

- In GitHub Desktop, right-click **“Current repository”** and select the option under **“View on GitHub”**:

    - **Windows**: *Open in Command Prompt* or *Open in Terminal*
    - **macOS**: *Open in Terminal*

    <img width="50%" alt="Open in Terminal location" src="https://github.com/user-attachments/assets/0631378f-f233-461a-b5ab-9974397fc41c" />

- A terminal window will open. Run the following command:

    ```bash
    dotnet build -f net10.0
    ```

- The first build may take some time. Wait until you see **“Build succeeded”**.

    <img width="50%" alt="Build command in terminal window" src="https://github.com/user-attachments/assets/1e693f95-657e-43db-bca5-2b032ecc8467" />

- Return to GitHub Desktop, right-click **“Current repository”**, and select **“Show/Reveal in …”**:

    - **Windows**: *Show in Explorer*
    - **macOS**: *Reveal in Finder*

- Navigate through the following folders:

    ```
    CutTheRope > bin > Debug > net10.0
    ```

- You will find the **CutTheRope-DX executable** ready to run 🎉

## Testing new features

To try out features that are still in development, click **“Current branch”** and select any branch listed under **“Recent branches”** or **“Other branches”**.

<img width="50%" alt="Branch switching" src="https://github.com/user-attachments/assets/67a7606f-236f-4704-bc85-8c8a54030622" />

After switching branches, rebuild the game by following the **“Compiling the game”** section.

## Updating the source

When new commits are pushed to the repository, the **“Fetch origin”** button will change to **“Pull origin”**.
Click it to download the latest updates.

You can also click **“Fetch origin”** manually at any time to check for new changes.