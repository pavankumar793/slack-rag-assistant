---
source_file: "https://wiki.aa.com/bin/view/Pilot%20Technology/Bidding%20and%20Trading/Pilot%20TTS/SINGLE%20CLICK-DR%20Documentation%C2%A0/"
source_name: "single-click-dr-documentation-aa-wiki"
source_hash: "aca50fa06f4ae1373245354f6b5acfa8e883583dd6208885e5a4a11a3a954f43"
chunk_id: "single-click-dr-documentation-aa-wiki-002"
chunk_index: 2
chunk_title: "Note:"
status: "unstaged"
---

- Swap Nextgen Traffic in Passive Region This job is responsible for swapping NextGen application traffic to the selected secondary region during a failover or DR exercise. Swap Nextgen Traffic in Passive Region (Passive region priority is 1 and Active region priority is 2)

- Stop Admin App Service in Active Region This job is responsible for stopping the Admin App Service in the primary region as part of a failover or DR process. Stop the Admin App service and disable traffic for Admin in Active Region

- Admin Health Check in Passive Region Check for Admin traffic is Disabled for Active Region and Enabled for Passive Region.

Steps which are not included in DR Automation process (Workflow) and to be followed during DR Process manually.

Below are the steps which needs to be done POST DR Process manually.

- Update the replicaset PODS count to min-4 & max-10 in Active Region and min-0 & max-0 in Passive Region.

- PROD Degradation alert should be disabled for passive region and enabled for Active Region

- DB Purge Update stats pipeline should be started in Active region and stop in Passive Region For Starting /Stopping the Update stats pipeline in PROD WEST please follow below steps Go to aa-aot-ptts2-prod-westus-rg --> Select ptts-adf (Data factory (V2)) resource --> Click on Launch Studio --> Select Author on the left Menu --> select update-statistics --> Select Tigger (1) --> Click on New/Edit --> Select Trigger sunday at midnight --> In the status option select started or stopped --> Click on OK --> Click on Publish all For Starting /Stopping the Update stats pipeline in PROD EAST please follow below steps Go to aa-aot-ptts2-prod-eastus-rg --> Select updatestats-prod (Data factory (V2)) resource --> Click on Launch Studio --> Select Author on the left Menu --> select update-statistics --> Select Tigger (1) --> Click on New/Edit --> Select Trigger Weekly at 8AM UTC --> In the status option select started or stopped --> Click on OK --> Click on Publish all

## Note:

LogAnaytics workspace Pricing tier should be changed to 100GB/Day in Active Region and Pay-As-You-Go in Passive Region- (Manually complete this step during DR with 31 days Gap)

- DR workflow:

### - Before and After DR:
