# [LabelThis] Development Setup in Unix

[LabelThis] installations steps follow closely the steps described in the [scribeAPI] wiki with slight modifications.  These instructions where for a debian based system. 

## System-wide Installation

[scribeAPI] used a community repo for mongodb, but we use the normal install.  These steps are run by the super user.  Scribe also uses node

  ```{bash}
  sudo apt-get install curl git mongodb nodejs npm
  sudo service mongodb start
  ```

Later on rails looks for ```node``` which on some debian systems doesn't exist, so you may need to use ```update-alternatives``` or  ```sudo ln -s /usr/bin/nodejs /usr/local/bin/node```

## User Space Installation

### RVM & Ruby

[scribeAPI] uses ```rvm``` in user-space to manage various ruby installs, which is good for this setup.  ```rvm``` is installed in user-space in your ```~/.rvm``` directory.  The instructions below install ruby 2.1.5 as the version to run [LabelThis].  ```rvm``` tries to update your shell profiles to prefer rvm installs over system, but that's not foolproof, so check that ```type ruby``` points to a ```~/.rvm/``` version.

  ```{bash}
  \curl -sSL https://get.rvm.io | bash
  source /home/`whoami`/.rvm/scripts/rvm
  rvm requirements
  rvm install 2.1.5
  rvm use 2.1.5 --default
  # Install gem bundle
  gem install bundle
  ```

### Clone [LabelThis]

Your system is getting close.  Next, setup your git repo for [LabelThis], and get the required gems, and npm packages installed for this project.

  ```{bash}
  git clone https://github.com/UCDavisLibrary/scribeAPI.git
  cd scribeAPI
  # Install the required Gemfiles
  bundle
  # Install package.json into node_modules
  npm install
  ```

Next, you need to setup some secret keys for your application.  These are required for both the application (for cookies) and for the ruby gem ```devise.rb```.  I'm not completely sure what the deployment strategy is, but for development, we can either create new keys, or save them.

```{bash}
export SECRET_KEY_BASE_TOKEN=`rake secret`
export DEVISE_SECRET_TOKEN=`rake secret`
```

Now you can setup your mongo database.  This ```project:load``` rake command will load the data from ```project/label_this``` directory, and populate the mongodb database.

```{bash}
rake project:load[label_this]
```

You can verify this by looking at your mongodb instance 

```{bash}
> show dbs
...
scribe_api_development  0.078GB
> use scribe_api_development
switched to db scribe_api_development
> show collections
groups
projects
subject_sets
subjects
system.indexes
workflows
>db.subjects.find().count()
4980
> db.subjects.findOne()
{
	"_id" : ObjectId("57e1c3cf8c818d306c00000c"),
	"type" : "root",
	"status" : "active",
	"classification_count" : 0,
	"secondary_subject_count" : 0,
	"classifying_user_ids" : [ ],
	"deleting_user_ids" : [ ],
	"creating_user_ids" : [ ],
	"subject_set_id" : ObjectId("57e1c3cf8c818d306c00000b"),
	"random_no" : 0.47827260077635514,
	"updated_at" : ISODate("2016-09-20T23:18:39.617Z"),
	"created_at" : ISODate("2016-09-20T23:18:39.611Z"),
	"location" : {
		"standard" : "/images/labels/2048x/0/Amerine-0002.jpg",
		"thumbnail" : "/images/labels/200x/0/Amerine-0002.jpg"
	},
	"meta_data" : {
		"category" : "Spain",
		"subcategory" : null,
		"identifier" : "0002"
	},
	"width" : 1366,
	"height" : 2048,
	"order" : 0,
	"workflow_id" : ObjectId("57e1c3cf8c818d306c000001"),
	"group_id" : ObjectId("57e1c3cf8c818d306c00000a")
}
> quit()
```

### Testing your installation

To test the server try `rail s`, and go to http://localhost:3000 in your browser

[scribeAPI]:https://github.com/zooniverse/scribeAPI/wiki/Setup-Unix
[LabelThis]:https://labelthis.lib.ucdavis.edu
