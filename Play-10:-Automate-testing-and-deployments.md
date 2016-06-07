## Checklist

**Create automated tests that verify all user-facing functionality**

Automated tests created to verify user-facing functionality are in the Github repository.

**Create unit and integration tests to verify modules and components**

Test Driven Development is being used wherein developers first develop a failing test for a user story, then write code to make the test pass, and then refactor the code to improve it.

**Run tests automatically as part of the build process**

Tests are run as part of the DevOps pipeline after the build is run.

**Perform deployments automatically with deployment scripts, continuous delivery services, or similar techniques**

The application is deployed to the Bluemix platform automatically via the DevOps pipeline.

**Conduct load and performance tests at regular intervals, including before public launch**

Load and performance tests have not been performed for the prototype application. These would have been performed for a production application and Bluemix provides third-party services such as Blazemeter and Load Impact to enable and automate load testing.

## Key Questions

Many of these questions apply more to a production environment than a prototype and so are not addressed in the response. Questions that apply to the prototype are addressed above and elsewhere in the supporting documentation.

**What percentage of the code base is covered by automated tests?**

**How long does it take to build, test, and deploy a typical bug fix?**

**How long does it take to build, test, and deploy a new feature into production?**

**How frequently are builds created?**

**What test tools are used?**

**Which deployment automation or continuous integration tools are used?**

**What is the estimated maximum number of concurrent users who will want to use the system?**

**How many simultaneous users could the system handle, according to the most recent capacity test?**

**How does the service perform when you exceed the expected target usage volume? Does it degrade gracefully or catastrophically?**

**What is your scaling strategy when demand increases suddenly?**