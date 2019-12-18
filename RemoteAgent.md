## Aim
To delete remote agent
## URL Pattern
http://localhost:6565/rest/v1/delete/RemoteAgent
## Input
Headers[Authorization:Basic XXXXXXXXXXX, manager-host:eginnovations.com, manager-port:8088, manager-ssl:false, Content-Type:application/json]
{
	"parameters" : 
	{
		"agentname" : "Vijay_agent",
		"hostip" : "192.168.8.143"
	}
}
## Output
{
        "messageStatus": "Succeed",
        "message": "Remote agent has been deleted successfully."
}