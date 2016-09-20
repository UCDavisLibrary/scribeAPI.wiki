# Scribe Setup in Unix

These steps follow closely the steps described in the [scribeAPI] wiki with slight modifications.  These instructions where for a debian based system.

## System-wide Installation

[scribeAPI] used a community repo for mongodb, but we use the normal install.  These steps are run by the super user.  Scribe also uses node

  ```{bash}
  sudo apt-get install curl git mongodb nodejs npm
  sudo service mongodb start
  ```

Later on rails looks for ```node``` which on some debian systems doesn't exist, so you may need to use ```update-alternatives``` or  ```sudo ln -s /usr/bin/nodejs /usr/local/bin/node```

## User Space Installation

### RVM & Ruby

[scribeAPI] uses ```rvm``` in user-space to manage various ruby installs, which is good for this setup.  ```rvm``` is installed in user-space in your ```~/.rvm``` directory.  The instructions below install ruby 2.1.5 as the version to run [LabelThis].  

  ```{bash}
  \curl -sSL https://get.rvm.io | bash
  source /home/`whoami`/.rvm/scripts/rvm
  rvm requirements
  rvm install 2.1.5
  rvm use 2.1.5 --default
  ```

### Clone [LabelThis]

Get ready to clone the system.

  ```{bash}
  git clone https://github.com/UCDavisLibrary/scribeAPI.git
  cd scribeAPI
  ```

6. Setup gems and modules:
  ```bash
  gem install bundle # if you don't already have it
  bundle
  npm install
  ```

7. Setup your project (replace 'PROJECT_KEY' with the name of your project e.g. 'emigrant')

   `rake project:load['PROJECT_KEY']`

8. Run the server: `rails s`, and go to http://localhost:3000 in your browser

Next step: [[Creating Your Project]]

[scribeAPI]:https://github.com/zooniverse/scribeAPI/wiki/Setup-Unix