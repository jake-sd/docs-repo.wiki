### Create a Github repo
You don't need to do anything else with this right now

### Create New Site or Install on WPEngine

If you are working on Social Driver's account, be sure to checkbox "Make Transferable" when creating the install so the site can be transferred to another account later on. 

Once the site is set up, add your public SSH Key, takes about 10 minutes to propagate. Then test:

```
$ ssh git@git.wpengine.com info
```

Next go to this page https://wpengine.com/git/ and follow all of the instructions, this page will:

1. Give you the WP site to download in zip form to set up a local copy
2. Give you instructions on setting up the gitignore file (best to copy from most recent SD project tho)
3. Give you instructions on setting up **Production** and **Staging** with Git

*NOTE:* In order to set up staging you need to login to the Dashboard, the page explains this but what it doesn't explain is how to get Dashboard Admin access. You need to go to WPEngine and click on PHPMyAdmin, go to Users, find the user and Edit. Clear out the Password listed, enter a new one and choose MD5 from the Dropdown. Save and you should be able to now login via WP Dashboard to finish setting up staging.

Set up the origin in Git to be the Github repo (same process as setting up **Staging** and **Production**)

```
git remote add origin git@github.com:socialdriver/futureready.git
```

Test to make sure **Origin, Production, Staging** are working

```
git remote -v
```

Following the above instructions you should have pushed your local files to Production and Staging, hold off for now on Github until Codeship is set up..

### Codeship
**Create a new project on Codeship.**

1. Connect with Github
2. Choose the Repo you set up at the top of this page
3. You don't need to do anything else other than click "Save and Go to Dashboard"
4. In the top right go to Project Settings
5. Click on "Deployment"
6. Choose "Branch is exactly" and then type "master" then Save Pipeline Settings
7. Choose Custom Script from the options
8. Paste in below information changing it with your project info
```
git config --global user.name "Codeship Deploy"
git config --global user.email "michael@socialdriver.com"
git remote add production git@git.wpengine.com:production/YOUR-SITE-NAME.git
git push production master -f
```

**Finish up Codeship Setup**

9. Go to Team Members and Add any other developers and add accounts@socialdriver.com
10. Go to General and transfer Codeship to accounts@socialdriver.com (this allows us to have unlimited builds that we pay for)
11. Copy the SSH Public Key and go to WPEngine
12. In Git Push in WPEngine, create a new name (mysite-codeship) and paste in the SSH key and save
13. Will take about another 10 minutes to propagate

### Push Local Repo to Origin
Push the local repo now to origin, it should trigger Codeship and Codeship should run properly. If Codeship kicks an error, review the error and debug or contact another SD developer for help.

```
git push origin master
```

### Add Codeship Image to Github Repo
Go to Codeship Project Settings and click on Notification, scroll to the bottom and copy and paste the Markdown code and paste it into your Github README file. This will alert users in Github of Codeship status.

### Finishing Up
Go grab a beer or two, walk around the block, take a deep breath cause now it's time to set up your Theme, Grunt, Sass, and more!