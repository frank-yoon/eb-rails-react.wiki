Welcome to the eb-rails-react wiki!
-----------------------------------

_eb-rails-react_ is a starter kit for creating a Ruby on Rails (RoR) with React project that will deploy to AWS Elastic Beanstalk.



Quick Start
-----------

### Clone this repo

`$ git clone https://github.com/frank-yoon/eb-rails-react.git`


### Change into the directory

`$ cd eb-rails-react`


### Check out the latest release.

`$ git checkout release/1`


### Start up the Rails web server

`$ rails server`


### Create credentials

`$ rails credentials:edit`

On successful execution, the command will create two files:

* config/credentials.yml.enc
* config/master.key

Do not commit `config/master.key` to a public repository; instead, put the master key in a password manager. By default, both Rails and this repository _.gitignore_ `config/master.key`. An alternative to including a master key via `config/master.key` is to configure it in the AWS Elastic Beanstalk Ruby environment property _RAILS_MASTER_KEY_.


### Create a source bundle

Create a source bundle containing the files created by Rails. The following command creates a source bundle named `rails-default.zip`.

```
$ cd eb-rails
$ zip ../rails-default.zip -r * .[^.]* -x@.exclude.lst
```


### Create a Ruby environment in AWS Elastic Beanstalk

https://us-east-1.console.aws.amazon.com/elasticbeanstalk/home?region=us-east-1#/newEnvironment?applicationName=Elastic%20Beanstalk%20Ruby%20Sample%20App

Configure the _Create a web server environment_ page as follows:

* Platform
  * Preconfigured platform: Ruby
* Base configuration
  * Application code: Upload your code

Click _Upload_. Configure the _Upload your code_ page as follows:

* Source code origin
  * Local file: Click _Choose File_. Choose your previously bundled source code (i.e., `rails-default.zip`) and then click _Upload_.

Click _Create environment_ – AWS will begin creating a Ruby environment.
