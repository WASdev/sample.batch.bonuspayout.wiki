### Start here

* [WDT Batch quickstart demo video](https://developer.ibm.com/wasdev/docs/write-java-batch-application-using-developer-tools/)

* [Create your first batch app in WDT](https://developer.ibm.com/wasdev/docs/creating-simple-java-batch-application-using-websphere-developer-tools/) - Includes WDT and Liberty install instructions!

* [Why Java Batch](https://developer.ibm.com/wasdev/docs/java-batch/) - Quick summary of the full batch function.

### Learn more

* [Techdoc Library](http://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102544) - Starts with **WP102544**, a complete view of WebSphere Liberty Batch, from executive summary to hands-on getting started walkthrough, plus a full set of links to a variety of other whitepapers and articles.

### Samples

* [The sleepy batchlet sample](https://github.com/WASdev/sample.batch.sleepybatchlet) Simple, doesn't use any 
management features.
* [The BonusPayout sample](https://github.com/WASdev/sample.batch.bonuspayout) More complicated sample.  Includes a chunk step using Derby DB, shows checkpoint, restart, batch management features such as the batchManager CLI, along with WDT and Maven integration.
* [Sample scripts](https://github.com/WASdev/sample.batch.misc) Sample scripts for invoking batchManager and batchManagerZos to submit jobs.
* [CICS Sample](https://github.com/cicsdev/cics-java-batch) A simple example of a JSR-352 batchlet running in Liberty in CICS and accessing the CICS task number.

### Other articles

* [WP102600](https://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102600) - How to configure to run specific jobs on specific servers in a multi-server environment.  Uses WLM classification on z/OS as the example, but the idea applies more generally.

* [WP102626](http://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102626) - Constructing a multi-server topology for dispatching and executing jobs in Liberty.

* [WP102603](http://www.ibm.com/support/techdocs/atsmastr.nsf/WebIndex/WP102603) - A tour of "Batch Events" published to a JMS topic hierarchy.  Subscribe to monitor job execution. 

* [Inline JSL article](https://developer.ibm.com/wasdev/docs/liberty-batch-inline-jsl/) - Break out your job definition (XML) from the rest of your application.

* [Scaling to multiple servers](http://www.ibm.com/developerworks/websphere/library/techarticles/1605_hoots-trs/1605_hoots.html) - Set up a multiserver environment for processing batch jobs with IBM WebSphere Liberty Java Batch:

* [IBM Workload Scheduler Plug-in for Liberty Batch](https://start.wa.ibmserviceengage.com/ibm/TWSSandbox/wa/wa_new_info.jsp?dmy=no&video=VF5TyZN-MP0&id=jsr352javabatch_info)

### Reference

* Official [Liberty Batch documentation](https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wlp.doc/ae/twlp_container_batch.html) in Knowledge Center.

* Official [WDT Batch tools documentation](https://www.ibm.com/support/knowledgecenter/SSAW57_liberty/com.ibm.websphere.wdt.doc/topics/t_container_batch.htm) in Knowledge Center.

### Essentials for command-line (batchManager) users!

* Don't use the CLI without our [Bash completion](https://github.com/WASdev/util.bash.completion) (tab assist) for the batchManager command line interface [here], (along with other Liberty Bash completion like for the **server** command).

### Other Links

* Track work on the [Batch 1.1 specification efforts](https://github.com/WASdev/standards.jsr352.batch-spec/wiki)
* [Some links](https://github.com/WASdev/sample.batch.bonuspayout/wiki/WebSphereComputeGridJavaBatch) to IBM's proprietary Java batch support, predating the JSR 352 standard.


### External (non-IBM) links

*Disclaimer*: Please note that, for the non-IBM content, IBM is not responsible for the accuracy and the completeness of the information provided.

* [Doctor Batch repo](https://github.com/zblservices/doctorbatch.io) - An external (not IBM) repo showing several Java batch-related things:  a pattern for mediating across both Compute Grid and JSR 352 interfaces, some sample readers/writers using JZOS libraries to do typical I/O on z/OS, some ODM integration.

