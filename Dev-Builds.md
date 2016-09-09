This project is [Travis](https://travis-ci.org/) CI enabled to automatically build every change that is checked in. Release versions are deployed to JCenter and Maven2 repo. Any SNAPSHOT versions are not automatically released, but can be accessed from [oss.jfrog.org repo](https://oss.jfrog.org/artifactory/repo/net/foragerr/jmeter/jmeter-gradle-plugin/) as shown below. This will always give you the newest passing build: 

:warning: Unreleased version stability should be considered beta status.

	buildscript {
		repositories {
			mavenCentral()
			maven {
				url 'http://oss.jfrog.org/artifactory/oss-snapshot-local'
			}
		}
		dependencies {
			classpath "net.foragerr.jmeter:jmeter-gradle-plugin:+"
		}
	}

    apply plugin: 'net.foragerr.jmeter'