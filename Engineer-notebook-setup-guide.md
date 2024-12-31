Welcome to the team! This guide will walk you through setting up your developer notebook with the necessary tools and configurations. Follow the steps below to get started.

---

## Prerequisites

Ensure your notebook meets the following requirements before proceeding:

- **Operating System**: Windows 10/11, macOS, or a supported Linux distribution
- **Memory**: Minimum 8GB RAM (16GB recommended)
- **Storage**: At least 50GB of free disk space

---

## Tools Installation

### 1. Visual Studio (Latest Version)

1. Download the installer from [Visual Studio Downloads](https://visualstudio.microsoft.com/downloads/).
2. Choose the appropriate version (Community, Professional, or Enterprise).
3. Select the following workloads during installation:
   - **ASP.NET and web development**
   - **.NET desktop development**
   - **AWS Explorer** (optional, but recommended)
4. Follow the on-screen instructions to complete the installation.
5. Open Visual Studio and sign in with your Microsoft account.
6. Install the [CodeMaid](https://marketplace.visualstudio.com/items?itemName=SteveCadwallader.CodeMaid) extension for Visual Studio, this extension is used to format and clean up code.

### 2. Visual Studio Code (Latest Version)

1. Download Visual Studio Code from [VS Code Downloads](https://code.visualstudio.com/Download).
2. Install the editor by following the platform-specific instructions.
3. Install the recommended extensions:
   - **C#**
   - **Docker**
   - **Prettier - Code Formatter**
   - **GitLens**
   - **AWS Toolkit**
4. Open VS Code and customize your settings as needed.

### 3. Docker Desktop (Latest Version)

1. Download Docker Desktop from [Docker Downloads](https://www.docker.com/products/docker-desktop).
2. Install Docker Desktop by following the on-screen instructions.
3. Start Docker Desktop and sign in with your Docker Hub account.
4. Verify the installation by running:
   ```bash
   docker --version
   ```

### 4. DBeaver (Latest Version)

1. Download DBeaver Community Edition from [DBeaver Downloads](https://dbeaver.io/download/).
2. Install the application by following the platform-specific instructions.
3. Launch DBeaver and configure your database connections as needed.

### 5. Git

We assume you already have a GitHub account before proceeding with this step.

1. Download Git from [Git Downloads](https://git-scm.com/downloads).
2. Follow the installation wizard to install Git.
3. Configure your Git user name and email:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```
4. Verify the installation by running:
   ```bash
   git --version
   ```

### 6. AWS CLI

1. Download the AWS CLI installer for your platform from [AWS CLI Downloads](https://aws.amazon.com/cli/).
2. Install the CLI by following the instructions on the page.
3. Verify the installation:
   ```bash
   aws --version
   ```
4. Configure your AWS credentials:
   ```bash
   aws configure
   ```
   Provide your Access Key ID, Secret Access Key, region, and default output format.

---

## Post-Installation Checklist

1. **Environment Variables**: Ensure the following paths are added to your system’s PATH variable:
   - Visual Studio and VS Code installation paths
   - Docker binary path
   - Git binary path
   - AWS CLI binary path

2. **Test Installations**:
   - Run Visual Studio and VS Code to verify they launch successfully.
   - Run `docker ps` to confirm Docker is running.
   - Test database connections using DBeaver.
   - Run a Git command (e.g., `git status`) in a repository.
   - Test AWS CLI by listing S3 buckets:
     ```bash
     aws s3 ls
     ```

---

## Additional Resources

- [Visual Studio Documentation](https://learn.microsoft.com/en-us/visualstudio/)
- [VS Code Documentation](https://code.visualstudio.com/docs)
- [Docker Documentation](https://docs.docker.com/)
- [DBeaver Documentation](https://dbeaver.io/docs/)
- [Git Documentation](https://git-scm.com/doc)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/)

---

[**Next: Environment-setup-guide**](./wiki/Environment-setup-guide)
