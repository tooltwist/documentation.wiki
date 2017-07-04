For this tutorial assuming that you already have a jenkins server, Git and GitHub plugin installed on jenkins and has an admin access on your project on GitHub.

### Step 1:

- Go to your jenkins server then click on new item.

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/1.png?raw=true)

### Step 2:

- Enter your project name
- Select on freestyle project
- Click OK

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/2.png?raw=true)

### Step 3:

- After creating new project navigate to Source Code Management section
- Click on Git
- Enter GitHub repository URL
- Enter Branch

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/3.png?raw=true)

Note: In order for this to work you must need to generate a personal access token in order for jenkins to communicate with your repo.

### 3.1
- Navigate to https://github.com (assumed that you already logged in)
- Click on settings

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/3.1.png?raw=true)

- Click on Personal access token
- Then click on Generate access token

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/3.2.png?raw=true)

- Enter token description
- Check on repo, this will grant a repo access on this token e.g. push/pull
- Click Generate Token

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/3.3.png?raw=true)

- After generating token, get the generated token and append it to your repo web url

e.g. https://{generated-token}@github.com/twistresources/arbys.git

- Then paste it on jenkins repository URL

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/3.4.png?raw=true)

### Step 4:

- Navigate to Build Triggers section
- Check GITScm polling
- Then save

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/4.png?raw=true)

### Step 5:

- Go to your project github repository
- Click on settings
- Integration & services
- Add Service
- Select on GitHub plugin

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/5.png?raw=true)

### Step 6:

- Enter jenkins url
- Save service

![](https://github.com/kelvinsantos/kelvinsantos.github.io/blob/master/wiki-img/How%20to%20create%20a%20freestyle%20project%20on%20jenkins%20with%20github%20webhook%20plugin/6.png?raw=true)