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
        "componentName": "WINDOWS_8.191",
        "testType": {
            "performance": [
                {
                    "testName": "Application Event Log",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "USEWMI": "Yes",
                        "LOGTYPE": "application",
                        "POLICYFILTER": "Yes",
                        "FILTER": "all",
                        "DDFORINFORMATION": "No",
                        "DDFORWARNING": "Yes",
                        "EVENTSDURINGRESTART": "No",
                        "STATELESSALERTS": "No",
                        "DD FREQUENCY": "1:1"
                    }
                },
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
                },
                {
                    "testName": "Domain Time Sync",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "NTP SERVER": "none"
                    }
                },
                {
                    "testName": "Failover Cluster Core Resources",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DD FREQUENCY": "1:1"
                    }
                },
                {
                    "testName": "Failover Cluster Disks",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Failover Cluster Network Connections",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Failover Cluster Networks",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Failover Cluster Nodes",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DD FREQUENCY": "1:1"
                    }
                },
                {
                    "testName": "Failover Cluster Services/Applications",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "SHOW RESOURCES": "No",
                        "DD FREQUENCY": "1:1"
                    }
                },
                {
                    "testName": "Failover Cluster Shared Volumes",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Failover Cluster Status",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Failover Cluster Storage Summary",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DD FREQUENCY": "6:1"
                    }
                },
                {
                    "testName": "Failover Cluster WMI Connectivity",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "File Status",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "FILENAME": "C\\Temp\\1.txt",
                        "DATE PATTERN": "No",
                        "MAX AGE IN HOURS": "none",
                        "IS FILE": "No"
                    }
                },
                {
                    "testName": "GPU Sensors",
                    "details": {
                        "TESTPERIOD": "10 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Handles Usage",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "HANDLE GROWTH LIMIT": "100000",
                        "IGNORE PROCESSES IN DD": "*ccSvcHst.exe*",
                        "SHOW SUB HANDLES IN DD": "No"
                    }
                },
                {
                    "testName": "Hard Drives",
                    "details": {
                        "TESTPERIOD": "10 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Mainboard Sensors",
                    "details": {
                        "TESTPERIOD": "10 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Memory Details",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Memory Usage",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "USEGLANCE": "No",
                        "CORRECT": "No"
                    }
                },
                {
                    "testName": "Network",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PACKETSIZE": "32",
                        "PACKETCOUNT": "5",
                        "TIMEOUT": "10",
                        "PACKETINTERVAL": "100",
                        "TARGETS": "none",
                        "DD FREQUENCY": "4:1"
                    }
                },
                {
                    "testName": "Network Traffic",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "OS Details",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "PROCESS LIMITS": "5",
                        "EXCLUDE PROCESS": "*svchost*"
                    }
                },
                {
                    "testName": "Page Files",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "REPORTTOTAL": "Yes",
                        "REPORTTOTALONLY": "Yes"
                    }
                },
                {
                    "testName": "Processes",
                    "details": {
                        "TESTPERIOD": "2 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "PROCESS": "notepad:*notepad*,Teams:*C:\\Users\\logesh.c\\AppData\\Local\\Microsoft\\Teams\\current\\Teams.exe --system-initiated*,eclipse:*eclipse*",
                        "WIDE": "Yes",
                        "USER": "none",
                        "IGNORECASE": "Yes",
                        "CORRECT": "Yes",
                        "ALARMTYPE": "Critical",
                        "USERPARAMS": "none",
                        "CORRECTIVESCRIPT": "ProcessTest_Num_procs_running.bat"
                    }
                },
                {
                    "testName": "Security Log",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "USEWMI": "Yes",
                        "LOGTYPE": "security",
                        "POLICYFILTER": "Yes",
                        "FILTER": "all",
                        "DD FREQUENCY": "1:1",
                        "USERS": "all",
                        "EVENTIDs": "all",
                        "SUCCESSEVENTSINDD": "none",
                        "FAILUREEVENTSINDD": "500",
                        "STATELESSALERTS": "No",
                        "EVENTSDURINGRESTART": "No"
                    }
                },
                {
                    "testName": "System Details",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DURATION": "5",
                        "SUMMARY": "Yes",
                        "USEIOSTAT": "No",
                        "USEPS": "No",
                        "INCLUDE WAIT": "No",
                        "USEGLANCE": "No",
                        "USE TOP FOR DD": "Yes",
                        "SHOW STEAL TIME": "No",
                        "EXCLUDE": "none"
                    }
                },
                {
                    "testName": "System Event Log",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "USEWMI": "Yes",
                        "LOGTYPE": "system",
                        "POLICYFILTER": "Yes",
                        "FILTER": "all",
                        "STATELESSALERTS": "No",
                        "DDFORINFORMATION": "No",
                        "DDFORWARNING": "Yes",
                        "EVENTSDURINGRESTART": "No",
                        "DD FREQUENCY": "1:1"
                    }
                },
                {
                    "testName": "System Time Change",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DD FREQUENCY": "1:1"
                    }
                },
                {
                    "testName": "TCP Port Status",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "TARGETPORTS": "7077,80",
                        "TIMEOUT": "60"
                    }
                },
                {
                    "testName": "Throughput",
                    "details": {
                        "TESTPERIOD": "30 mins",
                        "HOST": "192.168.8.191",
                        "UPLOADSIZE": "100",
                        "DOWNLOADSIZE": "100",
                        "URL": "http://eGDP119:7077",
                        "TIMEOUT": "60"
                    }
                },
                {
                    "testName": "UNC Path Checks",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "SHARENAME": "JagadishUNC@\\\\192.168.8.19\\C$",
                        "DOMAINNAME": "JagadishUNC@MAS",
                        "SHAREUSERNAME": "JagadishUNC@eguser"
                    }
                },
                {
                    "testName": "Uptime",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "DD FREQUENCY": "1:1",
                        "REPORTMANAGERTIME": "Yes",
                        "LOG LOCATION": "none"
                    }
                },
                {
                    "testName": "Windows Network Traffic",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "EXCLUDE": "VMware_Virtual_Ethernet_Adapter*",
                        "IS FULL DUPLEX": "Yes",
                        "REPORT BY CONNECTION ID": "No",
                        "SHOW TOP": "10",
                        "EVENT CAPTURE INTERVAL IN SECS": "10",
                        "TRACE": "No"
                    }
                },
                {
                    "testName": "Windows Processes",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "PROCESS": "TeamViewer:*C:\\Program Files (x86)\\TeamViewer\\Version9\\TeamViewer.exe*,OUTLOOK:*C:\\Program Files\\Microsoft Office\\root\\Office16\\OUTLOOK.EXE*",
                        "DDFORINFORMATION": "Yes",
                        "DD FREQUENCY": "1:1",
                        "WIDE": "Yes"
                    }
                },
                {
                    "testName": "Windows Services",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "SERVICENAME": "$unconfigured",
                        "CORRECT": "No"
                    }
                },
                {
                    "testName": "Windows Shares",
                    "details": {
                        "TESTPERIOD": "5 mins",
                        "HOST": "192.168.8.191",
                        "PORT": "NULL",
                        "SHARENAME": "Jagdish share@\\\\192.168.8.19\\C$",
                        "DOMAINNAME": "Jagdish share@MAS",
                        "SHAREUSERNAME": "Jagdish share@eguser",
                        "USE DIR": "No"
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
                    "testName": "Environment Entries",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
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
                    "testName": "IP Settings Configuration",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "SHOW PRIMARY DNS": "Yes"
                    }
                },
                {
                    "testName": "Network Adapters Configuration",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Operating System",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Page File Configuration",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Processor Configuration",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191",
                        "SHOW CLOCK SPEED": "Yes"
                    }
                },
                {
                    "testName": "Registry Entries",
                    "details": {
                        "TESTPERIOD": "15 mins",
                        "HOST": "192.168.8.191"
                    }
                },
                {
                    "testName": "Software",
                    "details": {
                        "TESTPERIOD": "15 mins",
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