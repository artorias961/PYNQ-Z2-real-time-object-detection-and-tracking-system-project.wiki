This guide explains how to set up Git on the PYNQ-Z2 board running version 3.0.1. It is highly recommended to configure Git during the initial setup if you plan to use Git repositories for your projects.

## Why Configure Git?
When using Git for version control on the PYNQ-Z2 board, you might encounter issues such as:

1. Git unable to detect an email address.
2. Errors related to the `$HOME` environment variable not being set.
3. Difficulty managing Git credentials.

This guide will walk you through resolving these issues.

## Step-by-Step Guide

### 1. Set the `$HOME` Environment Variable
Git requires the `$HOME` variable to locate its global configuration files. By default, this variable might not be set for the root user on the PYNQ board.

Run the following command to set the `$HOME` variable manually:
```bash
export HOME=/root
```

To make this change permanent, add the command to the `.bashrc` file:
```bash
echo "export HOME=/root" >> ~/.bashrc
source ~/.bashrc
```

### 2. Configure Git Username and Email
Git requires a username and email address to associate with commits. Set these using the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Replace `Your Name` and `your.email@example.com` with your actual name and email address.

### 3. Set Up Git Credential Helper
To avoid repeatedly entering your credentials for Git operations, set up the Git credential helper:

```bash
git config --global credential.helper store
```

This will store your credentials securely for future use.

### 4. Verify the Configuration
Ensure that all settings are applied correctly by running:

```bash
git config --global --list
```

You should see output similar to the following:
```
user.name=Your Name
user.email=your.email@example.com
credential.helper=store
```

### 5. Test Git Functionality
Test Git to confirm everything is working:

- Clone a repository:
  ```bash
  git clone <repository_url>
  ```
- Make a commit:
  ```bash
  echo "Test" > test.txt
  git add test.txt
  git commit -m "Initial commit"
  ```

### Notes
- These steps are specifically for PYNQ-Z2 (v3.0.1).
- Always ensure the `$HOME` variable is set before using Git.
- If you encounter further issues, try restarting the board after applying the configurations.

## Conclusion
Setting up Git on the PYNQ-Z2 board is straightforward and ensures smooth version control for your projects. Configuring these settings at the beginning saves time and avoids errors during development.
