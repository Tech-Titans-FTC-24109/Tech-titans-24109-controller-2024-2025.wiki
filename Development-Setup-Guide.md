# Tech Titans FTC #24109 — Development Setup Guide

Welcome to the team! Follow these steps to set up your local development environment and get ready to code for the 2026 competition season.

---

## Step 1: Set Up Your GitHub Authentication

Before cloning the repository, it is highly recommended to set up an SSH key for GitHub. This ensures secure and seamless authentication without typing your password every time.

### macOS

Before setting up GitHub authentication, install Apple's Command Line Tools by running:

```bash
xcode-select --install
```

This installs Git and other development tools required for working with the repository.

### Linux (and macOS SSH Setup)

Follow the **TheServerSide GitHub SSH Key Setup Guide** to configure your SSH keys:

- https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/GitHub-SSH-Key-Setup-Config-Ubuntu-Linux

> **Tip:** If you run into any issues during the setup, feel free to ask an AI assistant for troubleshooting help.

---

## Step 2: Install Android Studio

We use Android Studio for our FTC development. The easiest way to manage it is through the JetBrains Toolbox.

1. Download and install the **JetBrains Toolbox App**:
   - https://www.jetbrains.com/toolbox-app/
2. Open the Toolbox and install the latest **stable** version of **Android Studio**.
   - Avoid **Nightly** or **Canary** builds.
   - The **Rabbit** release is currently recommended.

---

## Step 3: Clone the Repository & Switch Branches

### 1. Clone the repository

```bash
git clone git@github.com:Tech-Titans-FTC-24109/Tech-titans-24109-controller-2024-2025.git
```

### 2. Open the project

Launch Android Studio and open the newly cloned project folder.

### 3. Switch to the competition branch

**Via Terminal**

```bash
git checkout competition-2026-decode
```

**Via Android Studio**

Use the **Git Branches** menu in the Git context menu and select **competition-2026-decode**.

---

## 🎉 You're Ready to Code!