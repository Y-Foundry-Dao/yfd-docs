---
layout: default
title: Setup YFD Docs
nav_order: 5
has_children: false
parent: Work Locally: Prerequisites
grand_parent: Contribute
last_modified_date: 2022-10-31
---

# Setup the `YFD-Docs` Development Environment

Start here after completing [Work Locally: Prerequisites](/docs/_info/contribute/setup-yfd-docs).

## Downloading the Docs Repo

## Github Desktop
### Cloning the Repository

1. In GitHub Desktop, go to **File** > **Clone Repository**.
2. Choose the **URL** tab and paste `https://github.com/Y-Foundry-DAO/yfd-docs`.
3. Select a local folder and click **Clone**.

![GitHub Desktop file menu](https://docs.github.com/assets/cb-100285/images/help/desktop/mac-file-menu.png)

4. Click **Current Branch** > **New Branch**, name it, and **Publish branch**.
5. Click **Open in Visual Studio Code** and choose **Trust the Authors**.

Branching overview:
https://docs.github.com/en/get-started/quickstart/github-flow

### Building the Docker Image + Container

1. `Command+Shift+P` (Mac) or `Ctrl+Shift+P` (Linux/Windows)
    - Dev Containers: Open Folder in Container
        - click the `Open` button in the dialog window
        - Select `From Dockerfile`

1. The Development Container will now build
    - Progress can be observed by clicking the blue `View Logs` text in the lower right corner
    - This process can take 5-10 minutes

### Create a new terminal in the VSC Console

1. Click the Plus Icon to open a new Container Terminal in VSC

![new terminal](/assets/images/vscode/console-terminal.png)

{: .important }
> If it's the first time you're opening yfd-docs:
> 1. Run `bundle install`
>   - then `bundle upgrade`

## Running the Jekyll Engine 
![run start yfd docs](/assets/images/vscode/start-yfd-docs.png)
1. Type `./start_yfd_docs.sh`
1. Press Enter

## Preview of Running YFD-Docs Instance
![yfd docs working](/assets/images/vscode/yfd-docs-jekyll-running.png)
