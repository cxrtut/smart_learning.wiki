# Introduction
This is a step by step tutorial on how to pull and push code to this repository, best practices when making changes and updates to branches.

## Initial setup
When setting up your project, please clone the repository and checkout your branch.
```bash
git clone https://github.com/cxrtut/smart_learning.git -b [Your_Branch]
```

Once you have the project and have checked out your branch, move on to the next step when making changes to your code.

## How to checkout your branch
In case you aren't working on your branch or haven't checked it out and only cloned the repo, Here's how you can checkout your branch to start working on it.

```bash
git checkout [Your_Branch_Name]
``` 

## Working on a feature
1. Pull Main branch
Before working on a feature (before making any changes to the code), please run the following command to ensure that your code is in sync with main to avoid having merge conflicts when creating a pull request.

```bash
git pull origin main
```

2. Make updates to code
You can now work on the feature that you were assigned, making updates and changes to the code to implement your feature.

3. Commit to your branch
Once you are done making changes to the code you can start by adding your code to your local repo database and then push it to your branch on the remote server. Use the following commands:

```bash
git add .
```
to add all the updated/modified files.

```bash
git commit -m "Your commit message"
```
This will commit your code to your local database and will not reflect on the remote server as yet!

**NB: Commit messages guide lines** <br/>
* **`DESCRIBE YOUR FEATURE IN THE FEWEST WORDS POSSIBLE`** <br/>
* **`DO NOT WRITE PARAGRAPHS WHEN DRAFTING COMMIT MESSAGES`** <br/>
* **`USE THE RPESENT TENSE WHEN DRAFTING COMMIT MESSAGES`** <br/>
* **`A SINGLE WORD AS A COMMIT MESSAGE WILL NOT BE ALLOWED`** <br/>
* **`YOUR COMMIT MESSAGES MUST BE DESCRIPTIVE AND ALIGN TO YOUR TASK`** <br/>

For your code to reflect on the remote server you need to run the following command, which will push your code to github
```bash
git push
```
**NB: Please make sure you are pushing to your own branch**

Once all the above steps have been completed, please move on to the next sections.

## Creating a Pull Request(PR) 

Congratulations you've made it this far in your code, you are now ready to make a PR for testing.

### 1. Step #1 <br/>
Head out to the repository on GitHub

### 2. Step #2 <br/>
Navigate to the pull request tab. <br/>
![screen1Git](https://github.com/user-attachments/assets/3ab39d61-9185-4c80-a61f-06cc94ce6080)

### 3. Step #3 <br/>
Once on PR tab, create a new PR <br/>
![screen2Git](https://github.com/user-attachments/assets/895d43d5-b479-4d7f-a1e7-c196a45ce51d)

### 4. Step #4 <br/>
Select where you want the PR to take effect from `base: testing, compare: your_branch` <br/>
![screen4Git](https://github.com/user-attachments/assets/061f09b4-b730-4856-8364-e103e604c412)

### 5. Step #5 <br/>
Create a title and description for your PR <br/>
![screen5Git](https://github.com/user-attachments/assets/ab776bff-0a69-41ef-8128-3297eea15715)

**NB: Use your ticket name as your PR title and your ticket description as your PR description**

### 6. Step #6 <br/>
Set the reviewer for your code, when creating a PR for testing, set @Kaizer as your code reviewer <br/>
![screen6Git](https://github.com/user-attachments/assets/81083418-2b5d-4add-8bda-244f782e0db5)


## Conclusion
Please follow this guide to avoid confusion and chaos, PLEASE AND THANK YOU!
