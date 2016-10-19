We decided to use AWS as our hosting solution from this project. It's a bit tricky to do this correctly, so here's a quick guide/report on what we did. For other groups following this guide, replace "interswellar" with the name of your application.

# AWS artifact requirements
AWS expects our Flask app to be organized in a particular way. Since we want to deploy from our repository, we need, at minimum, the following directory structure:

```
/interswellar
    /__init__.py
    /views.py
    /static
        /bootstrap.min.css
    /templates
        /index.html
/application.py
/requirements.txt
```

The requirements.txt file lists all the requirements needed to run the python program. This is the result of `pip freeze > requirements.txt`, assuming you are in the Flask virtualenv. The application.py file is sort of like the main method of your application. Elastic Beanstalk will basically run the following code in the root of your app to launch the application (not actually this because of security):

```
from application import application
application.run(host='0.0.0.0', port='80')
```

The views.py file lists all the routes defined for Flask. The static/ directory contains all the static resources the app needs, such as css files and js scripts. The templates/ directory contains all the Flask templates needed to render pages.

# Setting up AWS and Elastic Beanstalk
AWS has an all-in-one software stack called Elastic Beanstalk which supports python web apps, such as Flask apps. To get started, we first created an AWS account. There are a couple things that need to happen through the AWS management console here:

* Create an EB application in the us-east-1 datacenter called interswellar using a Python platform running the sample application
* Rename the default environment given to us by AWS to interswellar-prod
* Set interswellar-prod's CNAME to interswellar-prod.us-east-1.elasticbeanstalk.com
* In interswellar-prod's software configuration, map the /static/ path to interswellar/static/
* Set up an IAM user called interswellar-dev and grant them permissions to modify the elastic beanstalk environment and deploy new application versions. Make sure to copy down the AWS Access Key and Secret Key.

# Configuring the AWS environment
The easiest way to configure and deploy the Flask app manually to AWS is through the Elastic Beanstalk CLI, or `eb`. We installed the CLI locally on the lab machines with 

```
pip install --upgrade --user awsebcli
``` 

Note that because we are installing the CLI only locally, we also had to add `~/.local/bin` to our `$PATH`. 

Next, we initialized `eb` with 

```
eb init
```

This command prompted us for some information about our user, application, and environment (this is where we used our AWS Access Key and Secret Key).

Once in our repository, deploying new versions is as simple as merging our changes into master and running:

```
eb deploy
```

# Travis CI and Automated Deploys

Instead of always doing deployment manually (which can be somewhat tricky and error-prone), we set up Travis CI to automatically deploy to AWS after every passing build of the master branch. This is as easy as adding the following deploy target to our .travis.yml file

```
deploy:
- provider: elasticbeanstalk
  app: interswellar
  env: interswellar-prod
  bucket_name: elasticbeanstalk-us-east-1-963903243898
  region: us-east-1
  access_key_id:
    secure: <encrypted AWS access key>
  secret_access_key:
    secure: <encrypted secret access key>
  on:
    branch: master
```

The encrypted keys can be acquired by running `travis encrypt`. Note that the travis CLI is not installed on the lab machines. See https://docs.travis-ci.com/user/encryption-keys/ for details.

# DNS and Route 53
After our site was up at http://interswellar-prod.us-east-1.elasticbeanstalk.com, we needed to set up http://interswellar.me to redirect to our elastic beanstalk subdomain. AWS provides another useful service called Route 53 that makes this pretty easy:

1. Create a new Hosted Zone with the domain name
2. Create an A record with a blank subdomain, selecting the alias option and picking the name of the Elastic Beanstalk environment
3. Create a CNAME record pointing the www subdomain to the bare domain
4. Set the Namespace records in the Domain Registrar (in our case, Namecheap) to the NS records listed under Route 53
5. Wait up to 48 hours for DNS to propogate throughout the Internet.