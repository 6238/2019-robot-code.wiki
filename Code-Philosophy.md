# Coding a FRC robot

Welcome! This page is intended to provide a framework for how you should think about the code in this repo. The guidelines listed below talk about the process for how code should be **submitted**, how it will be **deployed**, and to what standard the code should be **maintained**. I will also list out the learning goals for this project.

## How should code be submitted?

In this repo, we are going to follow the Pull Request workflow for working with code. For more information about this workflow take a look at [Github PR Workflow](https://gist.github.com/Chaser324/ce0505fbed06b947d962#doing-your-work). At a high level, a pull request workflow works as follows:

**Prerequisite**:
0. Download the code via a `git clone` to your local machine.
```
git clone https://github.com/6238/2018-robot-code.git
```
---------------
**Normal Flow**
1. `git checkout master && git pull origin master` to refresh your local master state.
2. Master is protected, and no changes can be pushed to the master branch without approval.
3. Create a branch off of master with `git checkout -b BRANCH_NAME_HERE`
4. Check that you are on your new branch by typing `git status`
5. If you are on your new branch, edit the code to make the changes you'd like.
6. After making the changes, type `git status` to ensure that the changes show up in the git log.
7. The commit those changes to your branch with `git commit -a -m "SOME MESSAGE THAT TELLS ME WHAT THIS IS"`
8. After committing the changes, push the changes from your local branch up to the github repo using `git push origin BRANCH_NAME`
9. When you get the confirmation about the push, go ahead and go to the repo ([Github Repo 2018](https://github.com/6238/2018-robot-code)) and create a Pull Request. Make sure to select Master as the destination branch and your branch as the source. Remember: Source -> Master.
10. Ask your friends in programming to review your code. When 2 people approve your code, congrats! Its ready to merge into master.
11. Press the merge button and see your dreams come true!

## How should it be deployed?

Code deployment should be the way we do real life testing on the robot. Ideally, we also have some local testing (like JUnit or integration tests). However, that may take some time to setup and get right, so for now we're just going to use the robot for testing. The computer with the driver station is going to be our _Production Deployment Robot_. We will use it to deploy the _working master copy_ of the code to the robot.

Here are the steps:

1. Checkout master on the deploy computer.
2. `git pull origin master` on the master branch to update to the most recent version.
3. Open the code in eclipse, and deploy the code to the robot.
4. Go to the driver station to proceed with testing.

### Testing code before deploying
Sometimes you need to test your code when its in a branch before you can merge it in. Because we don't have unit testing, we might want to deploy the `branch` code to test it. In this case, instead of checking out and updating master on the deploy machine, we would checkout the branch we want to test.

For example:

1. Checkout BRANCH_NAME on the deploy computer.
2. `git pull origin BRANCH_NAME` to make sure you're up to date.
3. Open the code in eclipse and deploy the code.
4. Update the PR that is attached to the code with details about the results of the test. This should be written well enough that someone that didn't write your code can understand what happened and why.
5. Wait for approvals!

## What standard should we hold our code to?

Code maintenance is important and serves two functions:
1. Make sure the code is easy to read so logic is easy to understand
2. Make sure that code is written in the same way, so that bugs are easier to catch.

With regards to code style, I suggest we follow the google code style as best we can [Google Code Style](http://google.github.io/styleguide/javaguide.html). I leave it to the Programming leads and members to figure out how strict they want to be to this style.

With regards to how we should write our code, I suggest we follow the following process:
1. Write an issue that describes the change you wish to make.
2. Get someone to review and give you a thumbs up on the issue. This ensures that someone else thinks this is a good idea, and also builds awareness of the fix you're trying to do. If no one is willing to give you a thumbs up, don't worry, keep on going, but just remember that you may have to spend more time convincing your team members why the change is necessary.
3. Write the code with comments that describe the changes. Block comments are great for describing the purpose of the code.
4. When you create the PR, make sure to link the issue you wrote in step 1.

This will help document all the changes and why they were added or removed.
