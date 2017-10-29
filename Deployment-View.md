The deployment view, also known as the physical view, describes the system from a system engineer's perspective, and depicts the deployment of software components on the physical components. The main UML diagram used to represent the physical view is the deployment diagram.

# Deployment Diagram

[[images/DeploymentView.jpg]]

The diagram above depicts the deployment of the various software components that make up the Habitat platform:

* Habitat's android application is deployed on android devices running android (INSERT SPECS HERE)
* Habitat's PHP Interface and mySQL database are deployed on the LAMP Server
* Many android devices can send HTTPs requests to the single LAMP Server