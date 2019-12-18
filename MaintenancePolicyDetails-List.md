## Aim
To get list of maintenance policy details
## URL Pattern
http://localhost:6565/rest/v1/show/MaintenancePolicyDetails
## Input
Headers[Authorization:Basic XXXXXXXXXXX, manager-host:eginnovations.com, manager-port:8088, manager-ssl:false, Content-Type:application/json]
{
	"parameters" : {
		"policyname" : "Policy2"
	}
}
## Output
[
    {
        "policyName": "Policy2",
        "policyStatus": "Active",
        "policySchedule": [
            "Daily=08:00-09:30 20:15-20:30",
            "Last Day of Month=09:00-11:50",
            "Jan 22, 2020 - Jan 22, 2020=11:45-11:55",
            "First week monday of the month=07:15-07:45"
        ],
        "nextScheduleDate": "Dec 18, 2019 20:15-20:30",
        "associatedElements": {
            "host": [
                "eGManager"
            ],
            "component": [
                "CitrixSite:80"
            ],
            "test": [
                "EgTrendLogTest",
                "JvmClassInfoTest"
            ],
            "hostTests": [
                "Disk Space=192.168.8.121",
                "WINDOWS_8.191",
                "File Status=WINDOWS_8.191",
                "Windows_vijay"
            ],
            "componentTests": [
                "Citrix Logins=SUPT-VAD-XA-GER:1494",
                "SUPT-VAD-XA1:1494",
                "Machine Catalogs=CitrixSite:80"
            ],
            "testDescriptors": [
                "Agent Errors=error_log:Warnings",
                "Battery - ESX=Add-in Card 2 ROMB Battery 0",
                "System Board 1 CMOS Battery 0",
                "JVM Memory Usage=Heap Memory Usage",
                "Memory Pool_CodeHeap _non-nmethods_ (Non-heap memory)"
            ],
            "componentDescriptors": [
                "SUPT-VAD-XA-GER:1494=egin\\xdadmin"
            ]
        }
    }
]