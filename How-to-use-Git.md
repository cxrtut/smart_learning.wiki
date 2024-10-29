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

1. Step #1
Head out to the repository on GitHub
2. Step #2
Navigate to the pull request tab.
![Image](https://drive.google.com/file/d/10j8hN0DlGveKP9yO7KR1qEIC3cWmIokc/view?usp=sharing)
 
