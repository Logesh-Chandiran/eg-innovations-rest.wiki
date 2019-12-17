## Aim
To disable one or more Tests
## URL Pattern
http://localhost:6565/rest/v1/disable/EnableDisableTests
## Input
Headers[Authorization:Basic XXXXXXXXXXX, manager-host:eginnovations.com, manager-port:8088, manager-ssl:false, Content-Type:application/json]
{
	"parameters" : {
		"componenttype" : "Microsoft SQL",
		"tests" : "sql open cursors, windows cluster nodes"
	}
}
## Output
[
    {
        "messageStatus": "Succeed",
        "message": "Test(s) is/are disabled for this component type."
    }
]