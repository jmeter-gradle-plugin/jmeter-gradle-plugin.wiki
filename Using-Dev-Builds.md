:warning:  Dev builds likely unstable, use at your own risk!

	buildscript {
		repositories {
			jcenter()
			maven{ url 'https://repository.apache.org/content/repositories/snapshots'}

		}
		dependencies {
			classpath "net.foragerr.jmeter:jmeter-gradle-plugin:1.0.8-3.0-SNAPSHOT"
		}
	}