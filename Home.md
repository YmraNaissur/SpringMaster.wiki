**OVERALL DESCRIPTION**

All java classes and interfaces are placed in the **com.naissur.sectionXX** packages. Configuration files (e.g. Spring context .xml files) are placed in the appropriate folders in the project root.

For example, classes of section 4 are placed in the **com.naissur.section04** package, and Spring container configuration file **applicationContext.xml** for this section is placed in the folder **/section04**.

**QUICK GLIMPSE INTO SECTIONS**

[Section 04. Inversion of Control - XML configuration](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section04)

* Describes what **IoC** is and gives a simple example of **IoC**, using Spring container configuration with XML file.

[Section 05. Spring Dependency Injection - XML Configuration](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section05)

* Describes what is the **DI** and what types of the **DI** are most commonly used (_constructor_ and _setter_ injections). **DI** in this section is configured using XML config file.

[Section 06. Spring Bean Scopes and Lifecycle](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section06)
* Describes different bean **scopes** and shows how you can control bean **lifecycle** by calling custom methods on initialization and destroying beans.

[Section 07. Spring Configuration with Java Annotations - Inversion of Control](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section07)
* Describes how to implement **IoC** configuring **Spring** beans with Java annotations instead of XML configuration file.

[Section 08. Spring Configuration with Java Annotations - Dependency Injection](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section08)

* Describes the **DI** with annotations instead of XML file. Covers the following topics: constructor, setter, method and field **injection** types; qualifiers to **inject** dependencies if there are more than one implementation of the required interface; **injection** of values from property files.

[Section 09. Spring Configuration with Java Annotations - Bean Scopes and Lifecycle Methods](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section09)
* Describes how to configure **Spring bean scopes**, **initialization** and **destruction** methods using annotations.

[Section 10. Spring Configuration with Java Code](https://github.com/YmraNaissur/SpringMaster/tree/master/SpringMaster/src/com/naissur/section10)
* Describes how to configure **Spring beans** using Java code without **any** XML configuration files.