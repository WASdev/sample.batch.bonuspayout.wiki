# WebSphere Compute Grid

IBM first delivered a proprietary Java batch API in the *WebSphere Compute Grid* product, and the same functionality has been rolled into Websphere Application Server traditional, since Version 8.5.   Many of the constructs (including the basic XML-defined job with step artifacts implemented in Java) were adopted in the Java Batch 1.0 specification (JSR 352, led by IBM), the APIs are not backwards compatible, and a migration effort is required to go from the Compute Grid programming model to the JSR 352 standard.   

Likewise, many of the operational capabilities including scaling into a multi server WebSphere environment driven via an external scheduler are conceptually similar, but we have made some different design decisions in some areas.

Now that we've gotten past those disclaimers, (intended to avoid confusion), here are some links to the proprietary "Compute Grid" - based Java batch function in WebSphere Application Server traditional.


* [WP101783](https://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP101783) - White paper document collection 
  * Some of the broader points about modernizing mainframe batch using Java still apply though the finer details are different in Liberty Batch.
* [Quick getting started config](https://www.ibm.com/developerworks/community/blogs/aimsupport/entry/how_to_configure_java_batch_environment_in_webSphere_application_server85?lang=en)
* [KnowledgeCenter home](https://www.ibm.com/support/knowledgecenter/SS7K4U_9.0.5/com.ibm.websphere.zseries.doc/ae/cgrid_xdbsgrid.html)
* [Some troubleshooting tips](https://www.ibm.com/developerworks/community/blogs/aimsupport/entry/websphere_java_batch_common_issues_and_how_to_troubleshoot?lang=en)