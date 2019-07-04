# Install UML Metamodel to Eclipse 

## Context
Viatra engine requires the UML Metamodel to be able to define queries and execute transformations. Hence it is necessary to install UML Metamodel to Eclipse if someone would like to use/extend the _MD_plugin_skeleton_ project. On this page, we propose a generic workflow to install UML Metamodel as a _p2 repository_.

## Generic Workflow

### 1 Import MagicDraw's example project to Eclipse and change the target platform
 1. Start Eclipse
 1. File > Import > Existing project into workspace > Select archive file > `$Your MagicDraw installation$/openapi/ide/eclipse.zip` > check only `MagicDraw (MagicDraw/)` > click on "Finish".
 1. In the "Package Explorer", right click on `MAGIC_DRAW_INSTALL_DIRECTORY` under the newly imported project > Select "Properties" > Click on "Edit" > Set the value to `$Your MagicDraw installation$` > Click on "Ok".
 1. Open "MagicDraw bundles.target" > Click on "Set as Active Target Platform".

### 2 Create a feature package to host a p2 repository of UML Metamodel
 1. File > New > Feature Project
	* Project Name: `com.magicdraw.uml.metamodel`
	* Feature ID: `com.magicdraw.uml.metamodel`
	* Feature Name: `UML Metamodel`
	* Feature Version: 1.0.0.*
 1. Click on "Next" to select the referenced plugins
 1. Select "com.nomagic.magicdraw.uml2" and its dependencies (Check section "Current depenencies of UML2 plugin")
 1. Right click on the project and select "Export" > "Deployable Feature" > "Finish"
	* Destination: Directory - Select the destination where p2 repository will be hosted `$UML p2 repository$`
	* Options: "Package as individual JAR archives" and "Generate p2 repository"

### 3 Switch back to the original target platform
 1. Window > Preferences > Plug-in Development > Target Platform > Select "Running Platform"

### 4 Install UML metamodel to Eclipse
 1. Help > Install New Software... > Add... > Local... > Select `$UML p2 repository$`
 1. Uncheck "Group items by category" to see the installable feature
 1. Check "UML Metamodel" and click on "Next" then click on "Finish"

## Dependencies of UML2 plugin
This is the current list of dependencies of UML2 plugin `com.nomagic.magicdraw.uml2`. (MagicDraw 19 SP2)

* id="org.apache.log4j"
* id="org.eclipse.uml2.common"
* id="org.eclipse.core.runtime"
* id="org.eclipse.emf.ecore"
* id="com.nomagic.esi.api"
* id="com.nomagic.esi.emf"
* id="com.nomagic.ci.binary"
* id="com.nomagic.magicdraw.foundation"
* id="com.nomagic.annotations"
* id="com.nomagic.ci.binary"
* id="com.nomagic.ci.services"
* id="org.apache.servicemix.bundles.jsr305"
* id="cmof"
* id="javax.jmi"
* id="com.nomagic.esi.common"
* id="com.nomagic.esi.serializer"
* id="com.typesafe.akka.actor"
* id="io.dropwizard.metrics.core"
* id="com.esotericsoftware.kryo"
* id="com.nomagic.esi.config"
* id="com.nomagic.esi.services"
* id="com.typesafe.config"
* id="org.apache.commons.io"
* id="org.scala-lang.scala-library"
* id="com.nomagic.esi.core.msg"
* id="org.scala-lang.modules.scala-java8-compat"
* id="com.nomagic.magicdraw.core.diagram"
* id="com.nomagic.esi.api.messages"
* id="com.nomagic.esi.helper"
* id="io.dropwizard.metrics.graphite"

## Troubleshooting
- Installation of the UML Metamodel fails: `Cannot complete the install because one or more required items could not be found` 
  - There are missing dependencies of "com.nomagic.magicdraw.uml2" in the feature: check section **Dependencies of UML2 plugin**.