Agilefant is lot more than software - it's a lifestyle! Many [love Agilefant](https://github.com/Agilefant/agilefant/wiki/Testimonials) and many have [contributed](https://github.com/Agilefant/agilefant/wiki/Contributors) to it. Do you want to join the group?

### License

Agilefant is developed under a MIT-compatible [open source license](https://github.com/Agilefant/agilefant/wiki/License).

#### How to set up your development environment

In a nutshell (for longer instructions, [read this](https://github.com/Agilefant/agilefant/wiki/Installing-Agilefant-development-environment)):
* Install Java, Mysql, Apache Maven, Tomcat, and Eclipse.
* Add Maven Integration to Eclipse:
<dt> m2e - Maven Integration for Eclipse </dt>
<dt> m2e - slf4j over logback logging </dt>
<dt> m2e-wtp - Maven Integration for WTP (Incubation) </dt>
* Add Jrebel to Eclipse (optional)
<dt> JRebel </dt>
<dt> JRebel for Java EE </dt>
<dt> JRebel m2eclipse </dt>
* Create Tomcat server in Eclipse, add agilefant to the server
* Clone agilefant from https://github.com/Agilefant/agilefant
* Import the project to Eclipse
* Install third party programs needed for Agilefant
* Create database for Agilefant in Mysql
* Start the server. Agilefant will be running at: [http://localhost:8080/agilefant](http://localhost:8080/agilefant)

### Contributing

* Read the general and commit policies below
* Create a thread to our [forum](http://agilefant.freeforums.org) explaining what you plan to implement
* Create a GitHub repository, fork the latest release, implement your change and do a pull request

#### General policy

All changes and contributions to the [Agilefant repository](https://github.com/Agilefant/agilefant) are under the Agilefant license. Contributors will be credited at the [contributors](https://github.com/Agilefant/agilefant/wiki/Contributors). 

By issuing a pull request or sending your changes over in any other form, you accept the [Agilefant license](https://github.com/Agilefant/agilefant/wiki/License) to apply to your changes.

##### Pull request policy
* The necessary code has been written
* The code has been re-factored
* The implemented story has been tested ad-hoc
* Unit tests have been written and all tests are passing
* The commit contents are compatible with the Agilefant license