1. Download rpm manually and install Chrome browser
    yum install google-chrome-stable_current_x86_64.rpm

2. Download and install chrome driver
    1. Download chromedriver_linux64.zip and unzip the file for chromedriver executable
    2. cp chromedriver /usr/local/bin/
    3. chown root:root /usr/local/bin/chromedriver
    4. chmod 0755 /usr/local/bin/chromedriver
3. Install git
    yum install git
4. Install node/nvm and configure to use stable version
    1. curl https://raw.githubusercontent.com/creationix/nvm/v0.25.0/install.sh | bash
    2. nvm use stable 
5. Run tests
   