@Jexl31
function getPlanActors(instanceService, campaignId, subjectId, assessmentStep, assessmentStartDate) {

    var actors = null;
    var campaignInst = instances.findById(campaignId);
    
    var detailInstances = queries.instancesFromQuery('SDContAssessPlanDet', 'caCampaign', campaignInst);
    var filterControls = bw.filter(detailInstances, "e.localControl.objectId == '" + subjectId + "'");
    var planInst = bw.filter(filterControls, 'dates.toJavaLocalDate(e.controlSchedule.startDate).getMonthValue() == assessmentStartDate.getMonthValue()');
        
    if(assessmentStep == 'assess') {
        actors = instanceService.trusteesFromAttribute(planInst[0].objectId, 'assessor');
    } 
    
    else {
        actors = instanceService.trusteesFromAttribute(planInst[0].objectId, 'reviewer');
    }
    
    return actors;
}

candidates:#{functionService.invoke('ControlAssessment', 'getPlanActors', instanceService, execution.getVariable("campaignId"), assessmentSubjectId, 'assess', startDate)}
