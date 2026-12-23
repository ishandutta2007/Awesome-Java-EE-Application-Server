# Awesome-Java-EE-Application-Server

# Awesome-Java-EE-Application-Server

# Top Java EE / Jakarta EE Application Server Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Enterprise Jakarta EE / Java EE Runtimes, Servlet Containers, MicroProfile Cloud Runtimes & Lightweight Application Servers*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary enterprise suites** and **open-source projects** for **Java EE / Jakarta EE Application Servers**. These runtimes execute enterprise Java web applications, REST/SOAP services, distributed JTA transactions, JMS messaging, JPA persistence, and Eclipse MicroProfile cloud-native microservices across on-premises VMs, containers, and Kubernetes clusters.

**Examples** include Oracle WebLogic Server, IBM WebSphere, Red Hat JBoss EAP, WildFly, Apache Tomcat, Payara Server, Eclipse GlassFish, Eclipse Jetty, Open Liberty, and Caucho Resin (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for full-profile Jakarta EE / Java EE application servers (WildFly, Open Liberty, Payara Server Community, Eclipse GlassFish, Apache TomEE), high-speed Servlet containers (Apache Tomcat, Eclipse Jetty, Undertow), and modern MicroProfile / cloud-native enterprise runtimes (Quarkus, Helidon, Micronaut, Piranha Cloud) — ideal for enterprise Java architects, middleware engineers, and backend developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle WebLogic Server (OCI & Enterprise)](https://oracle.com)**  
  Enterprise Java EE / Jakarta EE application server engineered for mission-critical clustering, distributed transactions, Oracle Coherence data grids, and Kubernetes operator deployments.

- **[IBM WebSphere Application Server & WebSphere Liberty](https://ibm.com)**  
  Commercial enterprise Jakarta EE and MicroProfile runtime offering zero-migration upgrades, z/OS mainframe support, and hybrid cloud modernization tools.

- **[Red Hat JBoss Enterprise Application Platform (JBoss EAP)](https://redhat.com)**  
  Enterprise-supported Jakarta EE runtime built on open-source WildFly providing long-term security patches, clustering, and OpenShift cloud-native integration.

- **[Payara Server Enterprise & Payara Cloud](https://payara.fish)**  
  Commercial production-hardened Jakarta EE and MicroProfile application server derived from GlassFish with 10-year support lifecycles and serverless PaaS hosting.

- **[Apache Tomcat (Managed Cloud & Enterprise Support — VMware / Tomitribe)](https://apache.org)**  
  Commercial enterprise support distributions (such as VMware tc Server and Tomitribe) adding enterprise management, hardening, and SLA support for Apache Tomcat.

- **[Eclipse Jetty (Commercial Support — Webtide)](https://jetty.org)**  
  Enterprise support and custom consulting distributions for high-concurrency Eclipse Jetty HTTP/3, WebSocket, and Servlet deployments.

- **[Caucho Resin Pro](http://caucho.com)**  
  Commercial edition of the Resin Java application server featuring clustered session replication, hardware-accelerated SSL/HTTP caching, and enterprise monitoring.

- **[Azure App Service & Azure Red Hat OpenShift (Managed Java EE)](https://microsoft.com)**  
  Managed cloud PaaS offerings hosting JBoss EAP, WebLogic, WebSphere Liberty, and Tomcat workloads with automated scaling and Entra ID integration.

- **[AWS Elastic Beanstalk & ROSA (Managed Tomcat / JBoss EAP)](https://amazon.com)**  
  Managed AWS deployment environments simplifying Tomcat and enterprise Jakarta EE container orchestration, load balancing, and health monitoring.

- **[Omnifish GlassFish Commercial Support](https://omnifish.ee)**  
  Enterprise support and migration services led by core Eclipse GlassFish engineers for mission-critical Jakarta EE deployments.

## Open-Source GitHub Projects

- **[WildFly (`wildfly/wildfly`)](https://github.com)**  
  Apache-2.0 flexible, lightweight, managed Jakarta EE and MicroProfile application server by Red Hat powered by the Undertow web server and modular classloading.

- **[Open Liberty (`OpenLiberty/open-liberty`)](https://github.com)**  
  EPL-2.0 fast, cloud-native Java runtime by IBM implementing full Jakarta EE and Eclipse MicroProfile specifications with composable features and sub-second startup.

- **[Payara Server Community (`payara/Payara`)](https://github.com)**  
  CDDL / GPL-2.0+CE open-source Jakarta EE and MicroProfile application server forked from GlassFish featuring Hazelcast clustering, Payara Micro, and Docker/Kubernetes support.

- **[Eclipse GlassFish (`eclipse-ee4j/glassfish`)](https://github.com)**  
  EPL-2.0 / GPL-2.0+CE official Jakarta EE reference implementation providing full-profile enterprise Java APIs, web admin console, and clustering.

- **[Apache Tomcat (`apache/tomcat`)](https://github.com)**  
  Apache-2.0 industry-standard open-source Jakarta Servlet, Jakarta Pages (JSP), and WebSocket container powering millions of Java web applications worldwide.

- **[Apache TomEE (`apache/tomee`)](https://github.com)**  
  Apache-2.0 all-Apache Jakarta EE Web Profile and MicroProfile enterprise server assembled directly on top of Apache Tomcat with OpenEJB, OpenJPA, and CXF.

- **[Eclipse Jetty (`jetty/jetty.project`)](https://github.com)**  
  EPL-2.0 / Apache-2.0 lightweight, asynchronous HTTP/3, WebSocket, and Jakarta Servlet engine renowned for embeddability and high-throughput low-memory footprints.

- **[Undertow (`undertow-io/undertow`)](https://github.com)**  
  Apache-2.0 flexible, performant non-blocking and blocking web server written in Java by Red Hat serving as the core HTTP/Servlet engine inside WildFly.

- **[Quarkus (`quarkusio/quarkus`)](https://github.com)**  
  Apache-2.0 Kubernetes-native Java stack tailored for GraalVM and HotSpot supporting Jakarta EE (CDI, JAX-RS, JPA) and MicroProfile APIs with ultra-low RAM and instant boot.

- **[Helidon (`helidon-io/helidon`)](https://github.com)**  
  Apache-2.0 cloud-native Java microservices framework by Oracle implementing Eclipse MicroProfile and Jakarta EE Core Profile on virtual threads (Project Loom).

- **[Micronaut (`micronaut-projects/micronaut-core`)](https://github.com)**  
  Apache-2.0 modern JVM framework featuring compile-time dependency injection and Jakarta EE annotation compatibility without runtime reflection overhead.

- **[Piranha Cloud (`piranhacloud/piranha`)](https://github.com)**  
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
