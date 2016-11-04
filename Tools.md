## <a name="front_end"></a> Front-End    
When it came to implementing the front end there were several technologies to do the task at hand. Bootstrap was used heavily, with components such as the navigation menu, its grid system, and various css and js classes. For the landing page, the carousel photo application was adapted from a carousel example on [sitepoint.com](https://www.sitepoint.com/full-screen-bootstrap-carousel-random-initial-image/). It was implemented in Bootstrap with jQuery controlling the photo changes. The title bar and buttons are all from Bootstrap. The about page uses Bootstrap and parallax.js. The parallax library uses jQuery to display a different image behind each section. The commit and issue counts are from the GitHub API, so we make a new API call every time the page loads to get the most recent data. React is used to fill the table pages with whatever JSON we give to it. This allows us to have different numbers of columns for each model.  

Flask and Jinja are used for serving pages and templating. With these tools, we are able to have a single page that will be filled with different data depending on what URL path is accessed. Flask is able to render html files and serve them when a URL is visited. Jinja can find templates in the html file. The data Jinja uses is passed in through Flask before the page is rendered, so it can even send in data that will be used to populate the page through scripts that run on page load.  

The site is designed to keep content in blocks over a background image that relates to the current page contents. To keep focus on the content, the menu bar and all UI is in black and white. The content blocks separate content so that it is easy to see what information belongs to what part of the page, while allowing the related background image to show through, adding another layer to our otherwise flat pages. 

External CSS and JS libraries:  
**jQuery**:
* jquery.js  

**Parallax**:
* parallax.js  

**Formatting**:
* bootstrap.js  

**React**:
* react.js
* react-dom.js
* babel.min.js  

**Tables**:
* jquery.dataTables.min.js
* dataTables.bootstrap.js  

**Carousel**:
* carousel.js  

**Formatting**:
* bootstrap.css
* material.blue_grey-indigo.min.css  

## <a name="back_end"></a> Back-End
For the tools used for the back-end, we used Amazon Web Service's Elastic Beanstalk service for deployment. This allowed for a simpler way to deploy our web application as opposed to using Elastic Compute Cloud since there was less configuration needed. Elastic Beanstalk would automatically handle updating the application when a new push from Travis-CI occurred. The various tasks that Elastic Beanstalk would handle included: capacity provisioning, load balancing, and auto-scaling to application health monitoring. Even though Elastic Beanstalk retained the majority of control over the backend, it still allowed for us to have full control over the AWS resources that powered our application. Additionally, Elastic Beanstalk gave us access to underlying resources at any time. The web framework we used for our application was Flask as this was a nimble choice that helped us get up and running quickly. Flask is built in Python so we often used other Python libraries such as os or json in order to accomplish the various tasks that were at hand. We are currently using PostgreSQL for our database. We are using the Flack-SQLAlchemy extension in order to add support for SQLAlchemy to our application. This extension allows for a more uniform integration of SQLAlchemy with Flask. For the API endpoints, we are using Flask-RESTful in order to allow for calls to be made to our database in Flask.

## <a name="embedded_media"></a> Embedded Media
For embedded media, we used a star chart from [Aladin Sky Atlas](http://aladin.u-strasbg.fr/) and constellation images from the [IAU Constellation site](http://www.iau.org/). We made the mass visualizer ourself.