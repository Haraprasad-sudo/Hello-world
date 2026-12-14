@Jexl31
function createAttestationCampaigns(campaignId) {

    var campaign = instances.findById(campaignId);
    if (campaign == null) return null;

    var step_count = 0;

    for (obligation : campaign.obligations)
    {
        if (obligation != null && obligation.respnsblOwner != null)
        {
            for (owner_obj : obligation.respnsblOwner)
            {
                if (owner_obj != null)
                {
                    var person = instances.findById(owner_obj.objectId);
                    if (person != null)
                    {
                        step_count = step_count + 1;

                        var single_obligation_list = {};
                        single_obligation_list.add(obligation.objectId);

                        // Diagnostic label: shows exact execution number, obligation count, and owner count
                        var assess_label = "NEW_#" + step_count + " [Obls:" + campaign.obligations.size() + "|Ownrs:" + obligation.respnsblOwner.size() + "] " + obligation.label + " - " + person.label;

                        console.log("DIAGNOSTIC -> " + assess_label);

                        assessments.startWorkflowBuilder()
                            .workflowDefinitionKey("ComplianceAssessment_Workflow")
                            .assessmentType("PSComplianceAttestationAssessment")
                            .assessmentSubject(campaignId)
                            .assessmentLabel(assess_label)
                            .campaignIdentity(campaignId)
                            .startDate(bw.currentDate())
                            .endDate(bw.currentDate().plusDays(30))
                            .addAssessorTrustee(person)
                            .start();
                       
                    }
                }
            }
        }
    }
}

