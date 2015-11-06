The new shorthand to use the plugin is a incubating feature in Gradle since version 2.1. For older versions, or any version really, the older way to include the plugin looks like this:

	apply plugin: 'net.foragerr.jmeter'

	buildscript {
	    repositories {
			 maven {
			    url 'https://dl.bintray.com/jmeter-gradle-plugin/jmeter'
			 }
	    }
	    dependencies {
	        classpath "net.foragerr.jmeter:jmeter-gradle-plugin:latest.release"
	        
	        //for specific version use:
	        //classpath "net.foragerr.jmeter:jmeter-gradle-plugin:0.5.0-2.13"
	    }
	}


