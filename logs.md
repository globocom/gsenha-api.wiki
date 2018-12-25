# Logs

All requests are logged in this format:	
	
	In case of success:
		action=|api path| user=|username| src=|source address| result=|success|

	In case of failure:
		action=|api path| desc=|error description| result=|error| user=|username| src=|source address|

All logs are sent to stdout.