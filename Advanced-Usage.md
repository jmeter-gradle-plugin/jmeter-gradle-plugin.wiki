User settable parameters:

    File jmLog
    File testFileDir
    File jmPropertyFile //maps to -p, --propfile
    File customReportXslt

    Boolean ignoreErrors
    Boolean ignoreFailures
    Boolean remote
    Boolean enableReports
    Boolean enableExtendedReports

    List<File> jmTestFiles
    List<File> jmUserPropertiesFiles //maps to -S, --systemPropertyFile
    List<String> jmPluginJars
    List<String> jmUserProperties //maps to -J, --jmeterproperty
    List<String> includes
    List<String> excludes 

    String jmVersion
    String jmPluginVersion
    String resultFilenameTimestamp
    String reportPostfix
    String reportXslt
    String maxHeapSize
    String reportTitle