# Step by Step Configuration

Download the [jenkins cucumber plugin]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/downloads)

## Install the jenkins cucumber plugin

**Click the manage Jenkins link on the left hand navigation:**
![manage jenkins]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/manage_jenkins-1.jpg)

**Click Manage Plugins**
![manage plugins]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/manage_plugins.jpg)

**Click Advanced Tab on the Manage Plugins Page**
![advanced]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/advanced.jpg)

**Click Choose File and locate the jenkins-cucumber.hpi file you downloaded earlier**
**Click Upload to upload the hpi file to the Jenkins server**
![upload]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/upload.jpg)

**Click the Available Tab and scroll down to the bottom of the page**
**Click the install without restart button**
![install]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/install.jpg)

**Check the Restart Jenkins when installation is complete and no jobs are running box**
![restart]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/restart.jpg)

**After Jenkins restarts go back to the Manage Plugins page and click the Installed Tab**
**Check cucumber-reports is installed and is ticked and the version is correct**
![installed]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/installed.jpg)

**Open the configuration page for your job**
**If you are using ruby cucumber add a build shell step with cucumber --format json -o cucumber.json**
**Check the box: Publish 
![installed]
(https://github.com/masterthought/jenkins-cucumber-jvm-reports-plugin-java/raw/master/.README/configure_ruby.jpg)

