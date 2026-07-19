---
source_file: "https://wiki.aa.com/bin/view/Pilot%20Technology/Bidding%20and%20Trading/Pilot%20TTS/SINGLE%20CLICK-DR%20Documentation%C2%A0/"
source_name: "single-click-dr-documentation-aa-wiki"
source_hash: "aca50fa06f4ae1373245354f6b5acfa8e883583dd6208885e5a4a11a3a954f43"
chunk_id: "single-click-dr-documentation-aa-wiki-001"
chunk_index: 1
chunk_title: "SINGLE CLICK-DR Documentation - AA Wiki"
status: "unstaged"
---

# SINGLE CLICK-DR Documentation - AA Wiki

This Document explains the workflow of single Click DR Activity which automates the process of toggling (enabling/disabling or failing over) Azure services across different environments and regions. It is designed to support disaster recovery, failover, and operational toggling of Logic Apps, App Services, and related Azure resources.

The workflow is triggered manually using the workflow_dispatch event. This allows users to start the workflow from the GitHub Actions UI and specify custom input parameters. Input Parameters

To start the Workflow please follow the below steps. environment: Selects which environment (development, testing, staging, or production) the workflow will operate on.

| - Description: | The target environment for the operation. |
| --- | --- |
| - | Options: dev, test, test2, stage, prod |
| - | Default: test |

primary_region(region to shut down): Specifies the main region for the operation.

- Description: The primary Azure region where the main services are running.

- Options: east, west

Failover to Secondary Region (region to activate): Specifies the region to fail over to in case of disaster recovery or planned failover.

| - Description: | The secondary (failover) Azure region. |
| --- | --- |
| - | Options: west, east |
| Post | triggering the workflow, the pipeline will process the below steps |
| - | Login to Azure Cloud |

- Disable Logic Apps in Active region These steps are used to automate the disabling of five Azure Logic Apps (Poller, Generator, Executor, ccabatchcautocount, batchrunstatus) in the selected primary region as part of a failover in the workflow. After each disable action, runs a PowerShell script to verify that each Logic App (Poller, Generator, Executor, ccabatchcautocount, batchrunstatus) is now in the 'Disabled' state. Disable Poller LogicApp in Active region Disable Generator LogicApp in Active region Disable Exexcutor LogicApp in Active region Disable ccabatchcautocount LogicApp in Active region Disable batchrunstatus LogicApp in Active region Check Logic Apps status in Active region whether Disabled or not Poller LogicApp in Active region Generator LogicApp in Active region Executor LogicApp in Active region batchrunstatus LogicApp in Active region ccabatchcautocount LogicApp in Active region

- Stop ConsumerFunction App in Active Region This job is responsible for stopping the Consumer Function in the primary region as part of a failover or DR process. Disables the ConsumerFunction App in Active Region and wait for 3minutes

- Enable CCA Monitor Scheduler in east region Runbook Scheduler to delete CCA Files is enabled in Active Region

- Set Log Analytics to Pay-As-You-Go in Active region This step will modify the setting to Pay-As-You-Go as current pricing Tier

- Stop App Services in East Region This job disables all key App Services in the primary region as part of a failover or maintenance workflow and verify that the Poller and Generator App Services are stopped.. Stop Poller App Service and check the App Status in East Region Stop Generator App Service and check the App Status in East Region Stop SequenceEventProcessor App Services in East Region

- Failover DB to Passive Region This job is responsible for failing over the database to the selected secondary region as part of the DB failover workflow. Failover the DB to Passive Region and wait for 3minutes to complete routing

- Delete CCA Files in Passive Region This job ensures CCA files are properly cleaned up in the failover region during the DR sequence in the specified secondary Azure region as part of a failover process. It runs after the FailoverDB job completes.. Deletes CCA Files in Passive Region and hold for 3minutes

- Start App Services in Passive Region The job automates the process of starting the Azure App Services in the designated secondary region after a database failover. The job then triggers the start of the Poller, Generator, SequenceEventProcessor, and Admin App Services in the secondary regions. Finally, it verifies that the Poller and Generator App Services are running as expected. Start Poller App Service and check the App Status in East Region Start Generator App Service and check the App Status in East Region Start SequenceEventProcessor App Services in East Region Start Admin App Services in East Region Check Appservice status in Passive region whether Enabled or not Poller Appservice in Passive region Generator Appservice in Passive region Admin Appservice in Passive region

- Start ConsumerFunction App in Passive Region The job starts the Consumer Function app in the designated secondary region after database failover and CCA file cleanup. The workflow is started with the target environment and the enable action, ensuring the Consumer Function is activated in the failover region. Start ConsumerFunction App in Passive Region

- Set Log Analytics to 100GB tier in west region LogAnaytics workspace Pricing tier is be changed to 100GB/Day in Secondary Region

- Enable Logic Apps in Passive Region The job automates enabling Azure Logic Apps in the secondary region after a failover and triggers workflows to enable the Poller, Generator, and Executor Logic Apps in the secondary region. Enable Poller LogicApp in Passive region Enable Generator LogicApp in Passive region Enable Executor LogicApp in Passive region Enable Batchrunstatus logic app in Passive region Enable aa-ptts2-ccabatchautocount-logicapp in Passive Region Check Appservice status in Passive region whether Enabled or not Poller LogicApp in Passive region Generator LogicApp in Passive region Executor LogicApp in Passive region Batchrunstatus LogicApp in Passive region ccabatchautocount-logicapp in Passive Region

- Swap Nextgen Traffic in Passive Region This job is responsible for swapping NextGen application traffic to the selected secondary region during a failover or DR exercise. Swap Nextgen Traffic in Passive Region (Passive region priority is 1 and Active region priority is 2)

- Stop Admin App Service in Active Region This job is responsible for stopping the Admin App Service in the primary region as part of a failover or DR process. Stop the Admin App service and disable traffic for Admin in Active Region
