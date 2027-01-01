# KQL Practice

Queries from my Microsoft Sentinel home lab.

## Who changed what?

**Query:** [who-changed-what.kql](who-changed-what.kql)

**Question:** Who changed what in my Azure subscription in the last day? Actions from an unrecognized user can be an early sign of compromise or a mistake.

**What I found:** All of the activity came from my own account, including a tag I changed to generate test activity.

**What I'd check next:** If I saw an account I didn't recognize, I'd look at its IP address, what else it changed, and whether it had been given new permissions.

**Problem I solved:** My query ran but returned nothing. I checked the query, the diagnostic setting, and whether there was an event to send. Recreating the setting fixed it, though I didn't confirm why the first one failed.
