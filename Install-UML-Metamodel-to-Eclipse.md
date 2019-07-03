# Install UML Metamodel to Eclipse 

## Context
Viatra engine requires the UML Metamodel to be able to define queries and execute transformations. Hence it is necessary to install UML Metamodel to Eclipse if someone would like to use/extend the _MD_plugin_skeleton_ project. On this page, we propose a generic workflow to install UML Metamodel as a _p2 repository_.

## Generic Workflow

### Import MagicDraw's example project to Eclipse and change the target platform
 1. Start Eclipse
 1. File > Import > Existing project into workspace > Select archive file > `$Your MagicDraw installation$/openapi/ide/eclipse.zip` > check only `MagicDraw (MagicDraw/)` > click on "Finish".
 1. In the "Package Explorer", right click on `MAGIC_DRAW_INSTALL_DIRECTORY` under the newly imported project > Select "Properties" > Click on "Edit" > Set the value to `$Your MagicDraw installation$` > Click on "Ok".
 1. Open "MagicDraw bundles.target" > Click on "Set as Active Target Platform".

### Create a feature package to host a p2 repository of UML Metamodel
 1. File > New > Feature Project
	* Project Name: `com.magicdraw.uml.metamodel`
	* Feature ID: `com.magicdraw.uml.metamodel`
	* Feature Name: `UML Metamodel`
	* Feature Version: 1.0.0.*
 1. Click on "Next" to select the referenced plugins
 1. Select "com.nomagic.magicdraw.uml2" and its dependencies
 1. Right click on the project and select "Export" > "Deployable Feature" > "Finish"
	* Destination: Directory - Select the destination where p2 repository will be hosted `$UML p2 repository$`
	* Options: "Package as individual JAR archives" and "Generate p2 repository"

### Switch back to the original target platform
 1. Window > Preferences > Plug-in Development > Target Platform > Select "Running Platform"

### Install UML metamodel to Eclipse
 1. Help > Install New Software... > Add... > Local... > Select `$UML p2 repository$`
 1. Uncheck "Group items by category" to see the installable feature
 1. Check "UML Metamodel" and click on "Next" then click on "Finish"

## Troubleshooting
 * `Cannot resolve dependency...` There are missing dependencies of "com.nomagic.magicdraw.uml2" which needs to be traversed in the feature.
 * `Cannot complete the install because one or more required items could not be found` There are missing dependencies of "com.nomagic.magicdraw.uml2" which needs to be traversed in the feature.