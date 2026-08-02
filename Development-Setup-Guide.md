# Tech Titans FTC #24109 — Development Setup Guide

Welcome to the team! Follow these steps to set up your local development environment and get ready to code for the 2026 competition season.

---

## Step 1: Set Up Your GitHub Authentication
Before cloning the repository, it is highly recommended to set up an SSH key for GitHub. This ensures secure and seamless authentication without typing your password every time.

* **Guide:** Follow the [TheServerSide GitHub SSH Key Setup Guide](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/GitHub-SSH-Key-Setup-Config-Ubuntu-Linux) to configure your keys on Linux (probably works on Mac).
* *Tip:* If you run into any issues during the setup, feel free to ask an AI assistant for troubleshooting help.

## Step 2: Install Android Studio
We use Android Studio for our FTC development. The easiest way to manage it is through the JetBrains Toolbox.

1.  Download and install the [JetBrains Toolbox App](https://www.jetbrains.com/toolbox-app/).
2.  Open the Toolbox and download the latest stable version of **Android Studio** (avoid *Nightly* or *Canary* builds; the **Quail** release is recommended right now).

## Step 3: Clone the Repository & Switch Branches
Now it's time to pull the team's code onto your local machine and switch to our active development branch.

1.  **Clone the repository** by running the following command in your terminal:
    ```bash
    git clone git@github.com:Tech-Titans-FTC-24109/Tech-titans-24109-controller-2024-2025.git
    ```
2.  **Open the project:** Launch Android Studio and open the newly cloned `tech-titans` project folder.
3.  **Switch to the competition branch:** You need to check out the `competition-2026` branch. You can do this in one of two ways:
    * **Via Terminal:** Run `git checkout competition-2026`
    * **Via Android Studio:** Use the Git branch menu Git context menu to select and checkout `competition-2026`.

---

> 🎉 **You are now ready to code!**