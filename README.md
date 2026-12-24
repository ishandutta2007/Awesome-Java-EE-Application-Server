<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Java EE / Jakarta EE Application Servers Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ☕ Awesome-Java-EE-Application-Server

## 🚀 Top Java EE / Jakarta EE Application Server Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Enterprise Jakarta EE / Java EE Runtimes, Servlet Containers, MicroProfile Cloud Runtimes & Lightweight Application Servers*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / proprietary enterprise suites** and **open-source projects** for **Java EE / Jakarta EE Application Servers**. These runtimes execute enterprise Java web applications, REST/SOAP services, distributed JTA transactions, JMS messaging, JPA persistence, and Eclipse MicroProfile cloud-native microservices across on-premises VMs, containers, and Kubernetes clusters.



**Examples** include Oracle WebLogic Server, IBM WebSphere, Red Hat JBoss EAP, WildFly, Apache Tomcat, Payara Server, Eclipse GlassFish, Eclipse Jetty, Open Liberty, and Caucho Resin (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for full-profile Jakarta EE / Java EE application servers (WildFly, Open Liberty, Payara Server Community, Eclipse GlassFish, Apache TomEE), high-speed Servlet containers (Apache Tomcat, Eclipse Jetty, Undertow), and modern MicroProfile / cloud-native enterprise runtimes (Quarkus, Helidon, Micronaut, Piranha Cloud) — ideal for enterprise Java architects, middleware engineers, and backend developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Java EE / Jakarta EE application server and enterprise Java runtime market is estimated at **$18B–$25B+ annually** (spanning commercial licenses, cloud PaaS/container hosting, and enterprise support). The sector is **moderately fragmented**: hyperscalers and legacy enterprise vendors (AWS, Microsoft, IBM, Oracle, Red Hat) dominate large-scale production workloads, while a vibrant ecosystem of specialized open-source runtimes (Quarkus, Vert.x, Tomcat, Jetty, WildFly) and boutique support providers (Payara, Tomitribe, Webtide, OmniFish) compete strongly in cloud-native and microservices deployments.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Elastic Beanstalk & ROSA](https://amazon.com)** | Managed AWS deployment environments simplifying Tomcat and enterprise Jakarta EE container orchestration, load balancing, and health monitoring. | Elastic Beanstalk: $0 platform fee + EC2 from ~$0.0104/hr (`t3.micro`); ROSA from ~$0.171/hr per worker node + EC2/EBS | 12-month free tier: 750 hrs/mo of `t3.micro`/`t4g.micro` Single-Instance EC2 + 30 GB EBS storage (no free tier for ROSA) | ~$638B annual revenue (Amazon) |
| **[Azure App Service & ARO](https://microsoft.com)** | Managed cloud PaaS offerings hosting JBoss EAP, WebLogic, WebSphere Liberty, and Tomcat workloads with automated scaling and Entra ID integration. | App Service Basic B1 from ~$13.14/mo (Linux); ARO from ~$0.172/hr per vCPU | Always Free F1 tier: 60 CPU min/day, 1 GB RAM, 1 GB storage, 1 instance, no custom domain/SLA (no free tier for ARO) | ~$245B annual revenue (Microsoft) |
| **[IBM WebSphere & WebSphere Liberty](https://ibm.com)** | Commercial enterprise Jakarta EE and MicroProfile runtime offering zero-migration upgrades, z/OS mainframe support, and hybrid cloud modernization tools. | WebSphere Hybrid Edition starts at ~$759/VPC/year | 60-day full evaluation trial; free for local development/testing (or Open Liberty Always Free) | ~$62.8B annual revenue (IBM) |
| **[Oracle WebLogic Server (OCI & Enterprise)](https://oracle.com)** | Enterprise Java EE / Jakarta EE application server engineered for mission-critical clustering, distributed transactions, Oracle Coherence data grids, and Kubernetes operator deployments. | OCI License-Included from ~$0.12–$0.36/OCPU/hr + compute; BYOL $0 software fee | 30-day OCI free trial with $300 in credits (no Always Free WebLogic license) | ~$53B annual revenue (Oracle) |
| **[Apache Tomcat (VMware tc Server / Tomitribe)](https://apache.org)** | Commercial enterprise support distributions (VMware tc Server and Tomitribe) adding enterprise management, hardening, and SLA support for Apache Tomcat. | VMware tc Server bundled in Tanzu/Spring Runtime per-core/VM; Tomitribe custom annual support contract | VMware tc Server 30-day free trial; Apache Tomcat core is Always Free & open-source | ~$51.6B annual revenue (Broadcom/VMware; Tomitribe private) |
| **[Red Hat JBoss EAP](https://redhat.com)** | Enterprise-supported Jakarta EE runtime built on open-source WildFly providing long-term security patches, clustering, and OpenShift cloud-native integration. | Annual/multi-year subscription per core/socket (custom quote) or cloud PAYG hourly on AWS/Azure | Free via Red Hat Developer Program (local dev/test only, no prod SLA); 30- to 60-day enterprise evaluation trial | ~$3.4B+ standalone revenue ($34B IBM acquisition) |
| **[Caucho Resin Pro](http://caucho.com)** | Commercial edition of the Resin Java application server featuring clustered session replication, hardware-accelerated SSL/HTTP caching, and enterprise monitoring. | Starts at $699/year (up to 4 cores/CPU); $999/yr (6 cores); $1,499/yr (8 cores) | Always Free for development, QA, and evaluation environments (or Resin Open Source GPL) | ~$27M est. annual revenue (~$148M est. valuation) |
| **[Payara Server Enterprise & Payara Cloud](https://payara.fish)** | Commercial production-hardened Jakarta EE and MicroProfile application server derived from GlassFish with 10-year support lifecycles and serverless PaaS hosting. | Subscription per vCore/CPU core (custom quote) or Payara Cloud consumption-based via Azure Marketplace | Free trial available upon request / via Azure Marketplace; Payara Community is Always Free & open-source | ~$7.5M est. annual revenue (acquired by Azul) |
| **[Eclipse Jetty (Webtide)](https://jetty.org)** | Enterprise support and custom consulting distributions for high-concurrency Eclipse Jetty HTTP/3, WebSocket, and Servlet deployments. | Custom annual SLA & Webtide Harbor private Maven repo contracts (quote-based) | No free trial for commercial support; Eclipse Jetty core is Always Free & open-source (EPL-2.0 / Apache-2.0) | Private (undisclosed; boutique developer-owned) |
| **[OmniFish GlassFish Commercial Support](https://omnifish.ee)** | Enterprise support and migration services led by core Eclipse GlassFish engineers for mission-critical Jakarta EE deployments. | Custom annual Business/Enterprise support & patch contracts (quote-based) | Free PoC/pilot consultancy upon request; Eclipse GlassFish core is Always Free & open-source (EPL-2.0) | Private (undisclosed; boutique consulting firm) |



## 🛠️ Open-Source GitHub Projects

- **[Quarkus (`quarkusio/quarkus`)](https://github.com/quarkusio/quarkus)** [![GitHub_Stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=social&color=white)](https://github.com/quarkusio/quarkus/stargazers)  
  Apache-2.0 Kubernetes-native Java stack tailored for GraalVM and HotSpot supporting Jakarta EE (CDI, JAX-RS, JPA) and MicroProfile APIs with ultra-low RAM and instant boot.

- **[Eclipse Vert.x (`eclipse-vertx/vert.x`)](https://github.com/eclipse-vertx/vert.x)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-vertx/vert.x?style=social&color=white)](https://github.com/eclipse-vertx/vert.x/stargazers)  
  EPL-2.0 / Apache-2.0 polyglot, event-driven, non-blocking application toolkit on the JVM for building high-concurrency reactive microservices and web APIs.

- **[Apache Tomcat (`apache/tomcat`)](https://github.com/apache/tomcat)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/tomcat?style=social&color=white)](https://github.com/apache/tomcat/stargazers)  
  Apache-2.0 industry-standard open-source Jakarta Servlet, Jakarta Pages (JSP), and WebSocket container powering millions of Java web applications worldwide.

- **[Micronaut (`micronaut-projects/micronaut-core`)](https://github.com/micronaut-projects/micronaut-core)** [![GitHub_Stars](https://img.shields.io/github/stars/micronaut-projects/micronaut-core?style=social&color=white)](https://github.com/micronaut-projects/micronaut-core/stargazers)  
  Apache-2.0 modern JVM framework featuring compile-time dependency injection and Jakarta EE annotation compatibility without runtime reflection overhead.

- **[Eclipse Jetty (`eclipse/jetty.project`)](https://github.com/eclipse/jetty.project)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse/jetty.project?style=social&color=white)](https://github.com/eclipse/jetty.project/stargazers)  
  EPL-2.0 / Apache-2.0 lightweight, asynchronous HTTP/3, WebSocket, and Jakarta Servlet engine renowned for embeddability and high-throughput low-memory footprints.

- **[Helidon (`helidon-io/helidon`)](https://github.com/helidon-io/helidon)** [![GitHub_Stars](https://img.shields.io/github/stars/helidon-io/helidon?style=social&color=white)](https://github.com/helidon-io/helidon/stargazers)  
  Apache-2.0 cloud-native Java microservices framework by Oracle implementing Eclipse MicroProfile and Jakarta EE Core Profile on virtual threads (Project Loom).

- **[Undertow (`undertow-io/undertow`)](https://github.com/undertow-io/undertow)** [![GitHub_Stars](https://img.shields.io/github/stars/undertow-io/undertow?style=social&color=white)](https://github.com/undertow-io/undertow/stargazers)  
  Apache-2.0 flexible, performant non-blocking and blocking web server written in Java by Red Hat serving as the core HTTP/Servlet engine inside WildFly.

- **[WildFly (`wildfly/wildfly`)](https://github.com/wildfly/wildfly)** [![GitHub_Stars](https://img.shields.io/github/stars/wildfly/wildfly?style=social&color=white)](https://github.com/wildfly/wildfly/stargazers)  
  Apache-2.0 flexible, lightweight, managed Jakarta EE and MicroProfile application server by Red Hat powered by the Undertow web server and modular classloading.

- **[Open Liberty (`OpenLiberty/open-liberty`)](https://github.com/OpenLiberty/open-liberty)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLiberty/open-liberty?style=social&color=white)](https://github.com/OpenLiberty/open-liberty/stargazers)  
  EPL-2.0 fast, cloud-native Java runtime by IBM implementing full Jakarta EE and Eclipse MicroProfile specifications with composable features and sub-second startup.

- **[Payara Server Community (`payara/Payara`)](https://github.com/payara/Payara)** [![GitHub_Stars](https://img.shields.io/github/stars/payara/Payara?style=social&color=white)](https://github.com/payara/Payara/stargazers)  
  CDDL / GPL-2.0+CE open-source Jakarta EE and MicroProfile application server forked from GlassFish featuring Hazelcast clustering, Payara Micro, and Docker/Kubernetes support.

- **[Apache TomEE (`apache/tomee`)](https://github.com/apache/tomee)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/tomee?style=social&color=white)](https://github.com/apache/tomee/stargazers)  
  Apache-2.0 all-Apache Jakarta EE Web Profile and MicroProfile enterprise server assembled directly on top of Apache Tomcat with OpenEJB, OpenJPA, and CXF.

- **[Eclipse GlassFish (`eclipse-ee4j/glassfish`)](https://github.com/eclipse-ee4j/glassfish)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-ee4j/glassfish?style=social&color=white)](https://github.com/eclipse-ee4j/glassfish/stargazers)  
  EPL-2.0 / GPL-2.0+CE official Jakarta EE reference implementation providing full-profile enterprise Java APIs, web admin console, and clustering.

- **[Piranha Cloud (`piranhacloud/piranha`)](https://github.com/piranhacloud/piranha)** [![GitHub_Stars](https://img.shields.io/github/stars/piranhacloud/piranha?style=social&color=white)](https://github.com/piranhacloud/piranha/stargazers)  
  BSD-3-Clause modular, embeddable Jakarta EE and Servlet runtime engineered for fast cloud containers, serverless functions, and single-JAR deployments.



- **[Caucho Resin Open Source (`caucho/resin`)](https://github.com)**  

  GPL-2.0 fast Java application and web server featuring built-in load balancing, HTTP caching, and CDI/Servlet support.



- **[Apache Geronimo (`apache/geronimo`)](https://github.com)**  

  Apache-2.0 modular Java EE server runtime and enterprise component suite maintained by the Apache Software Foundation.



- **[Apache Karaf (`apache/karaf`)](https://github.com)**  

  Apache-2.0 lightweight, polymorphic OSGi and enterprise runtime container supporting Pax Web (Jetty/Tomcat/Undertow) and enterprise Java services.



- **[Eclipse Mojarra & OmniFaces (`omnifaces/omnifaces`)](https://github.com)**  

  Apache-2.0 / EPL-2.0 foundational Jakarta Faces (JSF) implementation and utility library widely paired with WildFly, Payara, and GlassFish enterprise apps.



- **[Hibernate ORM (`hibernate/hibernate-orm`)](https://github.com)**  

  LGPL-2.1 industry-standard Jakarta Persistence (JPA) implementation powering relational database mapping across WildFly, Quarkus, Tomcat, and enterprise Java servers.



### Additional Strong Open-Source Options



- **[Spring Boot (`spring-projects/spring-boot`)](https://github.com)** for embedding Apache Tomcat, Eclipse Jetty, or Undertow directly into self-contained executable Java JARs.

- **[Apache ActiveMQ Artemis (`apache/activemq-artemis`)](https://github.com)** for an Apache-2.0 high-performance Jakarta Messaging (JMS) broker embedded in WildFly and enterprise Java architectures.

- **[Eclipse Transformer (`eclipse-transformer/transformer`)](https://github.com)** and **[OpenRewrite (`openrewrite/rewrite`)](https://github.com)** for automating `javax.*` to `jakarta.*` namespace migrations across legacy Java EE applications.

- **[WildFly Glow (`wildfly/wildfly-glow`)](https://github.com)** for automatically provisioning minimal, trimmed WildFly server layers tailored strictly to the Jakarta EE APIs your WAR/EAR uses.

- **[Hibernate Validator (`hibernate/hibernate-validator`)](https://github.com)** for the reference implementation of Jakarta Bean Validation across enterprise Java runtimes.


## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Java-EE-Application-Server&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Java-EE-Application-Server&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! 🙏 If you found it useful, please consider giving it a ⭐ **Star**, **Forking** the repository, or **Sharing** it with your team.

[![Buy Me A Coffee](https://img.shields.io/badge/Sponsor-%E2%98%95%20Buy%20Me%20a%20Coffee-ff69b4?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Java-EE-Application-Server&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Java-EE-Application-Server_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Java-EE-Application-Server_growth.svg">
  </picture>
</a>
