# KQL Practice

Queries from my Microsoft Sentinel home lab.

## Who changed what?

**Query:** [who-changed-what.kql](who-changed-what.kql)

**Question:** Who changed what in my Azure subscription in the last day? Actions from an unrecognized user can be an early sign of compromise or a mistake.

**What I found:** All of the activity came from my own account, including a tag I changed to generate test activity.

**What I'd check next:** If I saw an account I didn't recognize, I'd look at its IP address, what else it changed, and whether it had been given new permissions.

**Problem I solved:** My query ran but returned nothing. I checked the query, the diagnostic setting, and whether there was an event to send. Recreating the setting fixed it, though I didn't confirm why the first one failed.



## Who was given new permissions?

**Query:** [who-got-permissions.kql](who-got-permissions.kql)

**Question:** Who was given permissions in the last day, and which role was granted? Permissions are at the forefront of IT Security. Any permissions granted are important to monitor because each user should have the least access they need, especially when the role is as powerful as Owner.

**What I found:** A role assignment I granted to myself: I granted Reader access to myself on a test Resource Group. The query shows who granted it, who received it, and the correlating `roleDefinitionId`.

**What I'd check next:** The query shows the request I made, not whether it succeeded, so I'd look for a correlating success event. If I didn't recognize the access granted, I'd check the `GrantedTo` field, confirm the change was approved, and check what actions were performed by that account afterward.

**Problem I solved:** I caught a mistake in my own analysis. I first assumed the `roleDefinitionId` I found in the event was the Reader role I had granted, but it didn't match Microsoft's built-in ID for Reader. It was the ID for Owner, recorded in the `Authorization` field as the role that allowed me to grant the change. The granted role was in the request body inside `Properties`, so I used `extract()` to make it into its own column. 
