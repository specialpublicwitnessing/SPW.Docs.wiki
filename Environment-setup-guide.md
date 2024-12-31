Follow these steps to set up your environment:

---
### 1. Install Windows Terminal
- Download Windows Terminal from the [Microsoft Store](https://www.microsoft.com/store/apps/9n0dx20hk701).
- Follow the installation instructions provided by the Microsoft Store.

### 2. Install Git

We assume you already have Git installed before proceeding with this step. If not, follow:

- Download and install Git from [Git&#39;s official website](https://git-scm.com/).
- During installation, choose the default settings or customize them according to your preferences.

### 3. Add Git to Windows PATH

- Navigate to the directory where Git is installed, typically `C:\Program Files\Git\bin`.
- Add this path to the Windows PATH environment variable:
  1. Open the Start menu and search for "Environment Variables."
  2. Click on "Edit the system environment variables."
  3. In the System Properties window, click on the **Environment Variables** button.
  4. Under "System Variables," find the `Path` variable and select it, then click **Edit**.
  5. Click **New** and enter the path: `C:\Program Files\Git\bin`.
  6. Click **OK** to save and close all windows.

### 4. Run `setup-local.sh`

- Navigate to the `IntegrationTests` directory, which is included in all API projects.
- Run the `setup-local.sh` script by executing the following command in the terminal:

```bash
./setup-local.sh
```

### 5. Install .NET Tools
The following .NET tools are required for this setup. Install them using the `dotnet tool install -g` command:

| Package ID                           | Version        | Commands                          |
|--------------------------------------|----------------|-----------------------------------|
| amazon.lambda.testtool-6.0          | 0.15.2         | dotnet-lambda-test-tool-6.0       |
| amazon.lambda.testtool-8.0          | 0.16.0         | dotnet-lambda-test-tool-8.0       |
| amazon.lambda.tools                 | 5.9.0          | dotnet-lambda                    |
| coverlet.console                    | 6.0.3          | coverlet                         |
| dotnet-reportgenerator-globaltool   | 5.4.3          | reportgenerator                  |
| dotnet-trace                        | 8.0.510501     | dotnet-trace                     |

Run the following commands to install each tool:

```bash
dotnet tool install -g amazon.lambda.testtool-6.0
dotnet tool install -g amazon.lambda.testtool-8.0
dotnet tool install -g amazon.lambda.tools
dotnet tool install -g coverlet.console
dotnet tool install -g dotnet-reportgenerator-globaltool
dotnet tool install -g dotnet-trace
```

### Notes

- Ensure that you have the necessary permissions to execute scripts on your system.
- If any dependencies are required by the script, the output will indicate them. Follow the instructions provided in the terminal to resolve any issues.

---

[**Previous: Engineer notebook setup guide**](Engineer-notebook-setup-guide)
