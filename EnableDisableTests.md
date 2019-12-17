## Aim
To get the list of Enabled & Disabled Tests
## URL Pattern
http://localhost:6565/rest/v1/show/EnableDisableTests
## Input
Headers[Authorization:Basic XXXXXXXXXXX, manager-host:eginnovations.com, manager-port:8088, manager-ssl:false, Content-Type:[{"key":"Content-Type","value":"application/json","description":""}]]
{
	"parameters" : {
		"componenttype" : "JBoss AS/EAP"
	}
}
## Output
[
    {
        "enabledTests": [
            "Application Event Log",
            "Disk Activity",
            "Disk Space",
            "HTTP",
            "Http Response Status",
            "Java Business Transactions",
            "Java Classes",
            "Java Exceptions",
            "JBoss Connectors",
            "JBoss Datasources",
            "JBoss EJBs",
            "JBoss JPA",
            "JBoss MQ Queues",
            "JBoss MQ Topics",
            "JBoss Servlet",
            "JBoss Sessions",
            "JBoss Transactions",
            "JBoss XA-Datasources",
            "JMX Connection to JVM",
            "JVM CPU Usage",
            "JVM File Descriptors",
            "JVM Garbage Collector",
            "JVM Memory Pool Garbage Collections",
            "JVM Memory Usage",
            "JVM Threads",
            "JVM Uptime",
            "Memory Usage",
            "Network",
            "Processes",
            "Security Log",
            "System Details",
            "System Event Log",
            "TCP",
            "TCP Port Status",
            "Uptime",
            "Web Service",
            "Windows Services",
            "Zing Memory Usage"
        ],
        "disabledTests": [
            "Application Connections",
            "Business Transaction Flow",
            "Dell Array Controllers",
            "Dell Drives",
            "Hardware - ArrayControl",
            "Hardware - Drive",
            "Hardware - Fan",
            "Hardware - Overview",
            "Hardware - Status",
            "Hardware - Temperature",
            "Hardware - Voltage",
            "Java Key Business Transactions",
            "JBoss JMS",
            "JVM GC",
            "JVM Leak Suspects",
            "Log File Monitor",
            "Log Monitor",
            "Network Traffic",
            "SiteMinder Web Access",
            "SSL Certificate Validity",
            "Throughput"
        ]
    }
]