# DevOps Module 1 - Git and GitHub Activity

## 1. Create the GitHub repository

1. Sign in at [GitHub](https://github.com).
2. Select **New repository**.
3. Enter a repository name, for example `quickbite-devops`.
4. Add a short description.
5. Choose **Public** or **Private**.
6. Add a README file.
7. Copy the HTTPS repository URL.

## 2. Run these commands

Replace `YOUR-GITHUB-USERNAME` and `quickbite-devops` with the values you use.

```bash
git --version

git clone https://github.com/YOUR-GITHUB-USERNAME/quickbite-devops.git
cd quickbite-devops

mkdir documentation
mkdir diagrams
```

Put the Markdown, code, and project files in the appropriate folders, then run:

```bash
git status
git add .
git commit -m "Add Module 1 project work"
git push origin main
```

### Before running the Git commands

Configure Git once on your computer:

```bash
git config --global user.name "Replace with your name"
git config --global user.email "Replace with your GitHub email"
```

## 3. Workflow diagram

```mermaid
flowchart LR
    A["Source<br/>Code"] --> B["Git /<br/>GitHub"]
    B --> C["CI:<br/>Migrate"]
    C --> D["Build &amp;<br/>Test"]
    D --> E["Package"]
    E --> F["CD:<br/>release"]
    F --> G["Production"]

    H["Continuous Integration (CI)<br/><br/>Frequently integrate code changes and automatically build/test them."]
    I["Continuous Delivery or Deployment (CD)<br/><br/>Deliver or deploy a validated build automatically to the target environment."]

    A --- H
    D --- H
    F --- I
    G --- I
```
