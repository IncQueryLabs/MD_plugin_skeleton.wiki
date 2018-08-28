## Goal

Let's say you want to expose some functionality that uses the MagicDraw API and can be invoked from the command line.

## Steps

### Implement command line action

Create a class that implements `com.nomagic.magicdraw.commandline.CommandLineAction`:

```java
public class ExampleAction implements CommandLineAction {

	private StartupReportConfiguration getConfiguration() {
		return StartupReportConfiguration.defaultValue();
	}

	@Override
	public byte execute(String[] args) {
            // code
        }

}
```

### Register command line action

Register the action during your plugin's initialization:

```java
public class ExamplePlugin extends Plugin {

	@Override
	public void init() {
		CommandLineActionManager.getInstance().addAction(new ExampleAction());
	}

}
```

### Run command line action

* Make sure your plugin is installed in MagicDraw
* Set the `MD_HOME` variable to the MagicDraw installation
* Execute the following bash script:

```bash
#!/bin/bash

if [ "$OS" = Windows_NT ]; then
    md_home_url_leader=$(echo "$MD_HOME" | sed -e 's/^/\//' -e 's/ /%20/g' -e 's/\\/\//g')
    md_home_url_base=$(echo "$MD_HOME" | sed -e 's/:/%3A/g' -e 's/ /%20/g' \
                                                    -e 's/\//%2F/g' -e 's/\\/%5C/g')
    cp_delim=";"
else
    md_home_url_leader=$(echo "$MD_HOME" | sed -e 's/ /%20/g')
    md_home_url_base=$(echo "$MD_HOME" | sed -e 's/ /%20/g')
    cp_delim=":"
fi

md_cp_url=file:$md_home_url_leader/bin/magicdraw.properties?base=$md_home_url_base#CLASSPATH

OSGI_LAUNCHER=$(echo "$MD_HOME"/lib/com.nomagic.osgi.launcher-*.jar)
OSGI_FRAMEWORK=$(echo "$MD_HOME"/lib/bundles/org.eclipse.osgi_*.jar)
MD_OSGI_FRAGMENT=$(echo "$MD_HOME"/lib/bundles/com.nomagic.magicdraw.osgi.fragment_*.jar)

CP="${OSGI_LAUNCHER}${cp_delim}${OSGI_FRAMEWORK}${cp_delim}${MD_OSGI_FRAGMENT}${cp_delim}\
`  `$MD_HOME/lib/md_api.jar${cp_delim}$MD_HOME/lib/md_common_api.jar${cp_delim}\
`  `$MD_HOME/lib/md.jar${cp_delim}$MD_HOME/lib/md_common.jar${cp_delim}\
`  `$MD_HOME/lib/jna.jar"

java -Xmx8192M -Xss1024K \
     -Dmd.class.path=$md_cp_url \
     -Dcom.nomagic.osgi.config.dir="$MD_HOME/configuration" \
     -Desi.system.config="$MD_HOME/data/application.conf" \
     -Dlogback.configurationFile="$MD_HOME/data/logback.xml" \
     -Dcom.nomagic.magicdraw.launcher=com.nomagic.magicdraw.commandline.CommandLineActionLauncher \
     -Dcom.nomagic.magicdraw.commandline.action=com.example.ExampleAction \
     -cp "$CP" \
     com.nomagic.osgi.launcher.ProductionFrameworkLauncher "$@"
```

## Further reading

* https://docs.nomagic.com/display/MD190/Running+programs+in+batch+mode
* https://docs.nomagic.com/display/MD190/Specifying+batch+mode+program+classpath+and+required+system+properties

## Usage in tests

This mechanism can be used to run a test suite and generate test reports during continuous integration. (Doing this using Maven's or Gradle's JUnit plugin is very complicated.) You have to create a new headless plugin that depends on your production plugin and will serve as the entry point for test execution.

### Add dependencies

Add test library dependencies to your build script:

```gradle
dependencies {      
    testCompile 'junit:junit:4.11'
    testCompile 'org.apache.maven.surefire:maven-surefire-common:2.19.1'
    testCompile 'org.apache.maven.surefire:surefire-api:2.19.1'
    testCompile 'org.apache.maven.surefire:surefire-junit4:2.19.1'
}
```

Make sure that these are also included among your plugin's runtime libraries.

### Create test runner action

* Include your test classes in a suite called `AllTests`
* The following command line action outputs the test report to a subdirectory called `target`:

```java
package com.renault.mbsw.mbswwizards.test.runner;

import org.apache.maven.plugin.surefire.StartupReportConfiguration;
import org.apache.maven.plugin.surefire.report.DefaultReporterFactory;
import org.apache.maven.surefire.common.junit4.JUnit4RunListener;
import org.apache.maven.surefire.report.ReportEntry;
import org.apache.maven.surefire.report.RunListener;
import org.apache.maven.surefire.report.SimpleReportEntry;
import org.junit.runner.Computer;
import org.junit.runner.JUnitCore;

import com.nomagic.magicdraw.commandline.CommandLineAction;
import com.renault.mbsw.mbswwizards.test.AllTests;

public class TestRunner implements CommandLineAction {

	private StartupReportConfiguration getConfiguration() {
		return StartupReportConfiguration.defaultValue();
	}

	@Override
	public byte execute(String[] args) {
		JUnitCore core = new JUnitCore();
		RunListener reporter = new DefaultReporterFactory(getConfiguration()).createReporter();
		final ReportEntry report = new SimpleReportEntry(AllTests.class.getName(), AllTests.class.getName());
		try {
			reporter.testSetStarting(report);
			core.addListener(new JUnit4RunListener(reporter));
			core.run(new Computer(), AllTests.class);
		} finally {
			// This step is responsible for creating the test logs
			reporter.testSetCompleted(report);
		}
		return 0;
	}

}
```

### Run on a CI server

Even headless mode requires a graphical environment, so you have to run the above script using xvnc. Put this in your Jenkinsfile:

```jenkins
pipeline {
	stages { 
		stage('Test') {
			steps {
				wrap([$class: 'Xvnc']) {
					sh "./test.sh"
				}
			}
		 }
	}
	post {
		always {
			junit testResults: 'target/*.xml'
		}
	}
}
```
