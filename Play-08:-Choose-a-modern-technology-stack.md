## Comment: IBM Bluemix and Softlayer cloud environment

The IBM Bluemix platform is powered by the world’s most popular open source projects. It allows new and existing apps, IaaS and Paas and on-premise and cloud resources to be brought together to to move cloud into the core business of a modern organization. Bluemix is a platform built to help organizations of all types to drive pervasive transformation.

## Checklist
**Choose software frameworks that are commonly used by private-sector companies creating similar services**

With developer-centric compute models, instant access to over 150 services – including ones that facilitate modern architecture and delivery practices around mobile, microservices, DevOps and continuous delivery – Bluemix makes it easier to ship powerful, high-quality software every day.

Bluemix includes runtimes for Java, Node.js, PHP, Python, Ruby, Go, and available Cloud Foundry community build-packs. Combined with DevOps services, the application runtimes enable a delivery pipeline that automates much of the iterative development process.

Bluemix enables teams to choose the right compute model for the right workload. Whether working on an application with OS access requirements or a stateless, high-volume web app or API, Bluemix offers compute services for nearly any workload.

Bluemix offers virtual servers, containers and Cloud Foundry app runtime environments to support demanding workloads that require customization, control and portability. Event-driven programming models and instant runtimes provide compute and application deployment models that abstract away lower-levels of infrastructure and enable developers to focus exclusively on apps or processes.

The Bluemix catalog of services has offerings in the following categories:
* Boilerplates
* Runtimes
* Container images
* Watson Services
* Mobile Services
* DevOps Services
* Web and App Services
* Network Services
* Integration Services
* Data and Analytic Services
* Security Services
* Storage Services
* Business Analytics
* Application Programming Interfaces
* Internet of Things Services

For a full catalog listing, see [the IBM Bluemix Catalog](https://console.ng.bluemix.net/catalog/).


**Whenever possible, ensure that software can be deployed on a variety of commodity hardware types** 

The IBM Bluemix Platform is built upon IBM's Softlayer Cloud IaaS which offers both bare-metal (Intel Xeon and IBM POWER 8) and virtual (Intel Xeon) servers running your choice of the following operating systems on Intel Xeon Servers: 
* CentOS
* CloudLinux
* Debian GNU/Linux
* FreeBSD
* Ubuntu Linux
* Microsoft Windows Server
* Citrix Xenserver
* Red Hat Enterprise Linux
* VMware ESXi
* Vyatta
* Parallels

For more information on Softlayer servers, see: [IBM Softlayer Servers](http://www.softlayer.com/cloud-servers)


**Ensure that each project has clear, understandable instructions for setting up a local development environment, and that team members can be quickly added or removed from projects**

With three integrated deployment models - spanning from our data centers to yours - Bluemix represents a new way to experience cloud. And with the ability to easily leverage both existing IT and new SaaS tools, Bluemix is built for teams that appreciate the value of using existing data, systems and processes to power everything that comes next.

Not only can IBM deliver Bluemix and the platform services layer as-a-service (PaaS), we can also operate the underlying infrastructure as-a-service (IaaS). This combination enables organizations to have a full-stack cloud experience. Infrastructure choices we support include OpenStack through Blue Box Local.

Bluemix Local is delivered as-a-service and in constant collaboration with your IT team. We partner on updates, platform health, patches and security fixes to ensure your environment is always current, available and ready for your apps and services. Across public, dedicated and on-premises cloud, the core Bluemix platform is always the same. This means you can easily build apps and services in Local and expand or migrate them to public or dedicated as your strategy grows or evolves over time.

For more information, see: [IBM Bluemix Local](http://www.ibm.com/cloud-computing/bluemix/local/)


**Consider open source software solutions at every layer of the stack**

Open source is the foundation of running modern applications in the cloud, which is why IBM is and IBMers are thrilled to be committers, maintainers, foundation members and consumers of the most exciting open source projects across cloud and data.

IBM participates in and contributes to more than 150 open source projects. These projects include Spark, OpenStack, Cloud Foundry, Open Contain Project, Node.js, CouchDb, Linux, Eclipse and an already established relationship with Apache.

With Bluemix, IBM delivers and runs many open source projects as-a-service across public, dedicated and on-premises deployment models. Many open source projects are valuable in isolation, but they become even more powerful in combination. We are not only delivering open tech in Bluemix, we’re helping drive upstream integration capabilities into the communities.

In addition to being a top contributor across many of the most popular open source projects in the industry, IBM is also a proud board member of OpenStack, Cloud Foundry Foundation, Node.js, Spark, Cloud Native Computing Foundation, Open Container Initiative, Open API, jQuery, ODPi and the Cloud Standards Customer Council.

For more information on open source in Bluemix and the Open Cloud at IBM, see:
* [IBM Bluemix Open Projects](http://www.ibm.com/cloud-computing/bluemix/open-projects/) 
* [IBM Open Cloud](https://www.ibm.com/cloud-computing/solutions/open-cloud)
* [IBM Open Developer](https://developer.ibm.com/open/)
* [IBM Open Development Projects](https://developer.ibm.com/open/projects/)

## Key Questions
**What is your development stack and why did you choose it?**

We used Node.js, AngularJS, Angular Materials, HTML5, CSS3, Github, Karma and Jasmine.
We chose that stack to comply with the RFI requirments for agile development and to develop "mobile first" while also allowing for PC browser usage with a common "look and feel" for the app. We focused on the open Android platform and our CSS front-end framework, Angular Materials, follows Google's Material Design specifications.

**Which databases are you using and why did you choose them?**

For this prototype, no database was needed, as local browser storage provided enough capability. In a production environment, we would use a relational database such as PostgreSQL or a noSQL DB such as CouchDB.
 
**How long does it take for a new team member to start developing?**

Since the IBM Bluemix Garage method employs the "pair-programming" concept, a new team member can start developing immediately.