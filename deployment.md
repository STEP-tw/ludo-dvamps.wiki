# Deployment.

## `Two ways of deploying ludo app on heroku.`
 
  1. Via github repository.
  2. By heroku CLI.

### 1. `Via Github Repository.`

Requirements.

A active heroku account.<br>
A active github account.<br>
A repository on github having all files of ludo app.

### `Steps Involve in deploying via github repository.`

1. Login to heroku account via browser.
2. Go to dash board.
  ![create-new-app](images/newApp.png)
3. Select name for your app.
  ![select-name](images/availableName.png)
4. Click on create app.
5. Select connect to github.
  ![connect-to-github](images/connectToGItHub.png)
6. Link your github account with heroku.
7. Enter the name of your app github repository.
  ![enterRepoName.png](images/enterRepoName.png)
8. Click on connect option.
  ![click-connect](images/clickConnect.png)
 ![connected.png](images/connected.png)
9. Open app by click on open app.
  ![open-app](images/openApp.png)


### 2. `Heroku CLI.`

Requirements.

A active heroku account.<br>
A active github account.<br>
A repository on github having all files of ludo app.<br>
Node
Heroku CLI install on your machine.

### `Steps Involve in deploying via heroku cli.`

1. While create app, select heroku cli method.
  ![heroku-cli](images/cli.png)
2. Go to your local repository of app.
3. Login to your heroku CLI using <br>
    `heroku login` command on terminal.
4. Connect your local repository to heroku using <br>
    `heroku git:remote -a YOUR_APP_NAME`.
5. Now push your repository by running this command.
    `git push heroku master`

