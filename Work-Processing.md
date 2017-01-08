# 1. Create Task

Go to [Trello](https://trello.com/) > [FrontDev](https://trello.com/b/zXVKfBzS/frontdev) board, create a new card in Task section.

Each task has to 2 fields, include Tilte (example: username-jq-ext01) and Description describe the what do the task do.

![](https://trello-attachments.s3.amazonaws.com/587220976703c6ac4a104d5f/58722301bf0afaa91c4169dd/a6e32ba6a80916ac39d88e0449fab7d3/%231.png)

# 2. Create Git branch

Checkout to **theme** branch and in order to create a new branch:

```
git checkout theme
git checkout -b username-jq-ext01
``` 

Once you are done making talk working on local, push it to the remote.

```
git push -u origin username-jq-ext01
```

# 3. Create Pull request

Go to [https://github.com/dhduc/FrontDev](https://github.com/dhduc/FrontDev) > Pull Request > New Pull Request.

Choose the branch that you want to merge it to theme branch.

![](https://trello-attachments.s3.amazonaws.com/587220976703c6ac4a104d5f/58722301bf0afaa91c4169dd/0b095692db6b07bfb583fd637e96c80c/%233.png)

**Note**:

base: choose theme branch

compare: username-jq-ext01

Check the differencea and hit to Create pull request button.

# 4. Update status.

Once we are done creating pull request on Github, update its status to the Trello task.

Move task to the Complete section, click it to open Details popup, click to Github button and attach the pull request just created as above.

![](https://trello-attachments.s3.amazonaws.com/587220976703c6ac4a104d5f/58722301bf0afaa91c4169dd/5c4efd6a14183d50e340de5c2db59fd8/%234.png)

# 5. Check in the Test site

Go to [FrontDev](http://frontdev.newbie-dev.net/) and check the result, when task complete on the Test site, please update its status to Close on the Trello board.

![](https://trello-attachments.s3.amazonaws.com/587220976703c6ac4a104d5f/58722301bf0afaa91c4169dd/e9db4bdec9ebac2f43a494f762f1057c/%235.png)

All done!