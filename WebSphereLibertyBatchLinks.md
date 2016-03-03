### Start here

* [WDT Batch quickstart demo video](https://developer.ibm.com/wasdev/docs/write-java-batch-application-using-developer-tools/)

* [Create your first batch app in WDT](https://developer.ibm.com/wasdev/docs/creating-simple-java-batch-application-using-websphere-developer-tools/) - Also includes instructions on installing WDT itself and pointing it to a Liberty runtime.

* [WP102544](https://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102544) - A nice set of documents giving a complete view of WebSphere Liberty Batch, at different levels of detail from overview to in-depth.

* [Why Java Batch](https://developer.ibm.com/wasdev/docs/java-batch/) - Another quick summary of the full feature set, in a single article.

### Other articles

* [WP102600](https://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102600) - Shows how to customize servers to run specific jobs on specific servers in a multi-server environment.  Uses WLM classification on the z/OS platform as an example, though the idea applies more generally.

* [WP102626](http://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102626) - Thoughts on constructing a topology for dispatch and execution of jobs across multiple Liberty servers.

* [WP102603](http://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102603) - A tour of "Batch Events" which can be published to a JMS topic hierarchy to enable various types of monitoring by your subscribers.

* [Inline JSL article](https://developer.ibm.com/wasdev/docs/liberty-batch-inline-jsl/) - Break out your job definition (XML) from the rest of your application.

### Reference

* Official [Liberty Batch documentation](https://www.ibm.com/support/knowledgecenter/SSD28V_8.5.5/com.ibm.websphere.wlp.doc/ae/twlp_container_batch.html) in Knowledge Center.

* Official [WDT Batch tools documentation](https://www.ibm.com/support/knowledgecenter/SSD28V_8.5.5/com.ibm.websphere.wdt.doc/topics/t_container_batch.htm) in Knowledge Center.

### Other samples

* [The sleepy batchlet sample](https://github.com/WASdev/sample.batch.sleepybatchlet) is a simpler sample using just the Java Batch 1.0 API, without the managed batch features.

### Ongoing specification efforts (Batch 1.1)
* [Start here](https://github.com/WASdev/standards.jsr352.batch-spec/wiki)

### Other links

* [Doctor Batch repo](https://github.com/zblservices/doctorbatch.io) - An external (not IBM) repo showing several Java batch-related things:  a pattern for mediating across both Compute Grid and JSR 352 interfaces, some sample readers/writers using JZOS libraries to do typical I/O on z/OS, some ODM integration.

### Older Material

* [Some links](https://github.com/WASdev/sample.batch.bonuspayout/wiki/WebSphereComputeGridJavaBatch) to IBM's proprietary Java batch support, predating the JSR 352 standard.
