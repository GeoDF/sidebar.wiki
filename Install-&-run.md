# Installation

Sidebar is a github action. To use it:

1. Copy and customize [GeodF/sidebar/.github/workflows/update_wiki_sidebar.yml](../.github/workflows/update_wiki_sidebar.yml) in the **.github/workflows** directory of your repository.

Then, it will be displayed as a new action in your Actions menu:

![action](https://github.com/user-attachments/assets/36b6ea13-3a5f-45d2-a116-3f78de0d6856)

2. **Edit** your update_wiki_sidebar.yml file, and **replace**
```
uses: GeodF/sidebar@dev
```
by
```
uses: GeodF/sidebar@v0
```
where "v0" is the tag of the last stable version. 

> [!WARNING]
> DO **NOT** use the "dev" version !

# Usage
1. Click on your **Update wiki sidebar** action:

![click_on_update_wiki_sidebar_action](https://github.com/user-attachments/assets/f2d1f644-3fbc-40d8-8f53-4e8f626d3549)

2. Click on **Run workflow**:

![run_workflow](https://github.com/user-attachments/assets/d1b9bedd-b071-48b7-94e5-a4b622332bf5)

3. Set [options](Options), and run the workflow:

![options](https://github.com/user-attachments/assets/323966c3-820d-41fe-9cf9-469f200e8d97)

