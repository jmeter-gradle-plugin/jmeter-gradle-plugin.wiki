:warning:  Dev builds likely unstable, use at your own risk!

Intermidiate dev builds have `-SNAPSHOT` in the version number and are not available from the gradle plugin repository. THey can be used from jfrog oss repo:

	buildscript {
		repositories {
			jcenter()
			maven {url 'https://dl.bintray.com/jmeter-gradle-plugin/jmeter'}
		}
		dependencies {
			classpath "net.foragerr.jmeter:jmeter-gradle-plugin:1.0.8-3.0-SNAPSHOT"
		}
	}