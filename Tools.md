Front-end, back-end, embedding-media services
:hammer: :wrench: :hammer_and_pick: :hammer_and_wrench: 

### <a name="front_end"></a> Front-End    
jQuery  
Bootstrap  
carousel adapted from https://www.sitepoint.com/full-screen-bootstrap-carousel-random-initial-image/   
parallax.js  
React
When it came to implementing the front end there were several technologies to do the task at hand. For the landing page, the carousel photo application was adapted from the website called sitepoint.com. It was implemented in Bootstrap. The parallax effect that can be observed on the about page used jQuery in order work properly. The parallax 

### <a name="back_end"></a> Back-End
For the tools used for the back-end, we used Amazon Web Service's Elastic Beanstalk service for deployment. This allowed for a simpler way to deploy our web application as opposed to using Elastic Compute Cloud since there was less configuration needed. Elastic Beanstalk would automatically handle updating the application when a new push from Travis-CI occurred. The various tasks that Elastic Beanstalk would handle included: capacity provisioning, load balancing, and auto-scaling to application health monitoring. Even though Elastic Beanstalk retained the majority of control over the backend, it still allowed for us to have full control over the AWS resources that powered our application. Additionally, Elastic Beanstalk gave us access to underlying resources at any time. The web framework we used for our application was Flask as this was a nimble choice that helped us get up and running quickly. Flask is built in Python so we often used other Python libraries such as os or json in order to accomplish the various tasks that were at hand. We are currently using PostgreSQL for our database. We are using the Flack-SQLAlchemy extension in order to add support for SQLAlchemy to our application. This extension allows for a more uniform integration of SQLAlchemy with Flask. For the API endpoints, we are using Flask-RESTful in order to allow for calls to be made to our database in Flask.

can use https://api.github.com/repos/cs373gc-fall-2016/interswellar/stats/contributors for live commit counts and things like that