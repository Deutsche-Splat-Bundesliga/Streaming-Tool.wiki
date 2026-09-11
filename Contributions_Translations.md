# Translation Contributions

This chapter will go over the necessary steps for people who wish to contribute to the translation of our streaming tool

## Prerequisites

Before starting, make sure you have [Git](https://git-scm.com) installed on your computer. If you're not familiar with Git, this guide will also go over how to create branches, how to create and push a commit, ...

## Cloning the repository

To clone the repository, head to the [main page](https://github.com/Deutsche-Splat-Bundesliga/Streaming-Tool) of the repository, click on the green "Code" button, and then copy the HTTPS-Link under "Clone"

After copying the link, open your "Git Bash" and navigate to the directory you wish to clone the repository in. Afterwards, type `git clone` into the command shell, copy the repository link into the shell, and then hit "Enter". The repository with all code files should exist in the folder `Streaming-Tool`

## Adding a new translation

### Creating a new translation file

All translations are stored in a json file under `Frontend/control-panel/public/i18n/<language-code>.json`. To create a new translation, create a copy of an existing file, and rename it to the language code for the language you wish to translate (For example, French -> `fr.json`).

### Changing translation texts

The translations are stored in a JSON format. Texts are declared with a **Key**, and then assigned a **Value**. If you wish to read more about the JSON format and how it behaves, please see https://www.json.org/json-en.html

```json
{
  "text.example": "Example",
  "text.do-something": "Do something"
}
```

In the example above, the key `text.example` is the object key used to get the translation text from this file. This key **must not** be changed! The value after the colon is the text that will be visible in the interface. This is the part you're allowed to change

If we were to translate the above into the German, it would look like this

```json
{
  "text.example": "Beispiel",
  "text.do-something": "Tu etwas"
}
```

### Creating and pushing a new branch for translations

Once you've added your changes or translations, make sure to first create and push a new branch using your Git Bash. You can do this with the following commands

```bash
# Checking out master, the stable branch with the current release, and getting all current changes
git checkout master
git pull

# Creating a new branch
git checkout -b feature/add-<language>-translations

# Pushing the branch to the upstream repository
git push -u origin feature/add-<language>-translations
```

### Creating and pushing your changes with commits

After you've created your new branch, you can then add and commit your changes with the following commands

```bash
# Get the current files we've changed in a list
git status

# Adding our changes to the staging are. Files in this area are the ones we'll commit
# Alternatively you can also used git add ., which will add ALL changed files immediately
git add Frontend/control-panel/public/i18n/<translation>.json

# Creating a commit with a message, and pushing it afterwards. Message are REQUIRED
git commit -m 'Add translations for xy language'
git push
```
