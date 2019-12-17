## Aim
To get list of test details
## URL Pattern
http://localhost:6565/rest/v1/show/ShowTestDetails
## Input
Headers[Authorization:Basic XXXXXXXXXXX, manager-host:eginnovations.com, manager-port:8088, manager-ssl:false, Content-Type:application/json]
{
	"parameters" : {
		"componenttype" : "microsoft windows",
		"componentname" : "WINDOWS_8"
	}
}
## Output
[
    {
        "componentType": "Microsoft Windows",
        "componentName": "WINDOWS_8",
        "testType": {
            "performance": [
                {
                    "testName": "CPU Core Sensors",
                    "details": {
                        "TESTPERIOD": "10 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Disk Activity",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DISKS": "Physical",
                        "USEEXE": "No",
                        "USE SUDO": "No",
                        "IOTOPLOCATION": "none",
                        "TRACE": "No",
                        "READ SIZE IN KB": "10",
                        "WRITE SIZE IN KB": "10",
                        "DISK RESPONSE TIME SECS": "1",
                        "EVENT CAPTURE INTERVAL IN SECS": "10",
                        "DISK BUSY PERCENT": "20"
                    }
                },
                {
                    "testName": "Disk Space",
                    "details": {
                        "TESTPERIOD": "10 mins",
                        "HOST": "192.168.8.191",
                        "DISCOVER NFS": "No",
                        "USE SUDO": "No",
                        "SUDO PATH": "none",
                        "SHOW ONLY FSTAB FS": "No",
                        "DOMAIN USER": "none",
                        "DOMAIN NAME": "none",
                        "TIMEOUT": "30",
                        "EXCLUDE": "none"
                    }
                },
                {
                    "testName": "Disk Users Quota",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                }
            ],
            "configuration": [
                {
                    "testName": "Drives",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Drives Capacity",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "REPORT PARTITIONS": "No"
                    }
                },
                {
                    "testName": "Hotfix/Patch",
                    "details": {
                        "TESTPERIOD": "30 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "System Manufacturer",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "USE SUDO": "No",
                        "SUDO PATH": "none"
                    }
                }
            ]
        }
    }
]