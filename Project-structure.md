Carina test project is structured as standard Maven project:
```
carina-demo
|-- pom.xml
|-- src/test/java        // TestNG tests
|-- src/test/resources   // Test data: API templates, TestNG suites, XLS data sheets
    |-- api
    |-- testng_suites
    |-- xls
|-- src/main/java        // Page objects, API domains, utilities
|-- src/main/resources   // Localization bundles, configuration properties, MyBatis profiles
    |-- l18n
```