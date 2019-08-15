React UI Frameworks
===================

This starter kit includes examples of several React UI frameworks.


[Material-UI](https://material-ui.com "Material-UI")
----------------------------------------------------

### Theme: Paperbase

https://themes.material-ui.com/themes/paperbase/

`$ git checkout framework/mui/paperbase-eb`

[Live Preview on AWS EB](http://ebrubyapp-env-paperbase.saus52v4ft.us-east-1.elasticbeanstalk.com/ "Paperbase")


### Theme: Onepirate

https://themes.material-ui.com/themes/onepirate/

`$ git checkout framework/mui/onepirate-rails-eb`

[Live Preview on AWS EB](http://elasticbeanstalkrubysampleapp-env-leads.saus52v4ft.us-east-1.elasticbeanstalk.com/ "Onepirate")


[Grommet](https://v2.grommet.io "Grommet")
----------------------------------------------------

`$ git checkout framework/grommet`

[Live Preview on AWS EB](http://ebrubyapp-env-grommet.saus52v4ft.us-east-1.elasticbeanstalk.com/ "Grommet")


Deploying to AWS Elastic Beanstalk
==================================

To deploy any one of these examples to AWS Elastic Beanstalk, one will first need to do a git merge from _release_ or _master_.

Example:

```
$ git checkout framework/mui/onepirate-rails-eb
$ git branch feature/myApp
$ git checkout feature/myApp
$ git merge release/v1
```

Resolve any merge conflicts, commit the changes, bundle the source, and deploy to AWS Elastic Beanstalk.
