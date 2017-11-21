# Reason why we migrated to TBroyer
- ``` Mojo``` tied to GWT Version, so once GWT Released another version then you need to wait also for the mojo gwt-maven-plugin to have the same released to marry the GWT.
- ``` TBroyer ``` aims to have a plugin that runs independently without waiting for new releases from GWT.
- ``` TBroyer ``` does not require the gwt-servlet anymore.
- ``` TBroyer ``` has custom packaging called ``` gwt-lib ``` (Which GMD Core projects used) & ``` gwt-app ``` (For web application specific)
- ``` TBroyer ``` Support multi-module project.
- [Other benefits from Thomas Broyer](https://stackoverflow.com/questions/37910365/what-is-the-difference-between-net-ltgt-gwt-maven-and-org-codehaus-mojo-gwt-maven)
- Also there's a [NOTICE](https://gwt-maven-plugin.github.io/gwt-maven-plugin/) saying that 

> The legacy maven plugin (Mojo) is still supported but it is strongly encouraged 
> to use the new one (TBroyer) for new projects.

# Migration Steps 

1. Add the plugin to your POM and enable extensions:
``` xml
  <plugin>
    <groupId>net.ltgt.gwt.maven</groupId>
    <artifactId>gwt-maven-plugin</artifactId>
    <version>…</version>
    <extensions>true</extensions>
  </plugin>
```

2. Configure your module name in the plugin:

``` xml
  <configuration>
    <moduleName>com.example.app.App</moduleName>
    <!-- This will support still when your packaging is  war instead of gwt-app -->
    <skipModule>true</skipModule>
  </configuration>
```

3. Install your project
```
   mvn clean install
```

4. Running your project
```
   mvn gwt:codeserver
```

# References
[TBroyer Official Github Repo](https://github.com/tbroyer/gwt-maven-plugin) <br/>
[TBroyer Official Documentation](https://tbroyer.github.io/gwt-maven-plugin/)
