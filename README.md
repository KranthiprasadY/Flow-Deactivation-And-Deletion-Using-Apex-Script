# Flow-Deactivation-And-Deletion-Using-Apex-Script
Script to retrieve all flow versions, deactivate any active versions, and then delete all flow versions.


String flowApiName = 'FLOW_API_NAME';
 
String sessionId   = UserInfo.getSessionId();
String baseUrl     = URL.getOrgDomainUrl().toExternalForm();
String apiVersion  = 'v65.0';
 
Http http = new Http();
 
// Email recipients
List<String> recipients = new List<String>{ 'email Address to get notified once the script ran' };
 
// Start building email body
String emailBody = 'Flow Cleanup Report\n\n';
emailBody += 'Flow DeveloperName: ' + flowApiName + '\n';
emailBody += 'Executed by: ' + UserInfo.getName() + ' (' + UserInfo.getUserEmail() + ')\n';
emailBody += 'Date/Time: ' + Datetime.now().format('yyyy-MM-dd HH:mm:ss z') + '\n\n';
 
Boolean overallSuccess = true;
String errorSummary = '';
 
// Step 1: Query all versions
 
List<String> versionIds = new List<String>();
String definitionId = null;
Boolean hasActiveVersion = false;
Integer totalVersions = 0;
 
try {
    String query = 'SELECT Id, VersionNumber, Status, DefinitionId ' +
                   'FROM Flow ' +
                   'WHERE Definition.DeveloperName = \'' + String.escapeSingleQuotes(flowApiName) + '\' ' +
                   'ORDER BY VersionNumber DESC';
 
    String queryUrl = baseUrl + '/services/data/' + apiVersion + '/tooling/query/?q=' + EncodingUtil.urlEncode(query, 'UTF-8');
 
    HttpRequest qReq = new HttpRequest();
    qReq.setEndpoint(queryUrl);
    qReq.setMethod('GET');
    qReq.setHeader('Authorization', 'Bearer ' + sessionId);
    qReq.setHeader('Content-Type', 'application/json');
 
    HttpResponse qRes = http.send(qReq);
 
    if (qRes.getStatusCode() == 200) {
        Map<String, Object> jsonResp = (Map<String, Object>) JSON.deserializeUntyped(qRes.getBody());
        List<Object> records = (List<Object>) jsonResp.get('records');
 
        totalVersions = records.size();
        emailBody += 'Found ' + totalVersions + ' versions:\n';
 
        for (Object r : records) {
            Map<String, Object> rec = (Map<String, Object>) r;
            String vId    = (String) rec.get('Id');
            Integer vNum  = (Integer) rec.get('VersionNumber');
            String status = (String) rec.get('Status');
 
            emailBody += '  • Version ' + vNum + ' | ID: ' + vId + ' | Status: ' + status + '\n';
 
            if (definitionId == null) definitionId = (String) rec.get('DefinitionId');
            if ('Active'.equals(status)) hasActiveVersion = true;
            versionIds.add(vId);
        }
    } else {
        overallSuccess = false;
        errorSummary += 'Query failed (HTTP ' + qRes.getStatusCode() + '): ' + qRes.getBody() + '\n';
    }
} catch (Exception e) {
    overallSuccess = false;
    errorSummary += 'Query exception: ' + e.getMessage() + '\n';
}
 
// Step 2: Deactivate if active version exists
 
if (hasActiveVersion && definitionId != null && overallSuccess) {
    emailBody += '\nDeactivating flow...\n';
 
    try {
        String deactUrl = baseUrl + '/services/data/' + apiVersion + '/tooling/sobjects/FlowDefinition/' + definitionId;
 
        HttpRequest dReq = new HttpRequest();
        dReq.setEndpoint(deactUrl);
        dReq.setMethod('PATCH');
        dReq.setHeader('Authorization', 'Bearer ' + sessionId);
        dReq.setHeader('Content-Type', 'application/json');
        dReq.setBody('{"Metadata": {"activeVersionNumber": 0}}');
 
        HttpResponse dRes = http.send(dReq);
 
        if (dRes.getStatusCode() == 204) {
            emailBody += 'Deactivation successful.\n';
        } else {
            overallSuccess = false;
            errorSummary += 'Deactivation failed (HTTP ' + dRes.getStatusCode() + '): ' + dRes.getBody() + '\n';
        }
    } catch (Exception e) {
        overallSuccess = false;
        errorSummary += 'Deactivation exception: ' + e.getMessage() + '\n';
    }
}
 
// Step 3: Delete all versions
 
if (overallSuccess && !versionIds.isEmpty()) {
    emailBody += '\nDeleting versions...\n';
    Integer successCount = 0;
    Integer failCount = 0;
 
    for (String vId : versionIds) {
        try {
            String delUrl = baseUrl + '/services/data/' + apiVersion + '/tooling/sobjects/Flow/' + vId;
 
            HttpRequest delReq = new HttpRequest();
            delReq.setEndpoint(delUrl);
            delReq.setMethod('DELETE');
            delReq.setHeader('Authorization', 'Bearer ' + sessionId);
 
            HttpResponse delRes = http.send(delReq);
 
            if (delRes.getStatusCode() >= 200 && delRes.getStatusCode() < 300) {
                successCount++;
                emailBody += '  Deleted: ' + vId + '\n';
            } else {
                failCount++;
                emailBody += '  Failed: ' + vId + ' (HTTP ' + delRes.getStatusCode() + '): ' + delRes.getBody() + '\n';
                overallSuccess = false;
            }
        } catch (Exception e) {
            failCount++;
            emailBody += '  Exception deleting ' + vId + ': ' + e.getMessage() + '\n';
            overallSuccess = false;
        }
    }
 
    emailBody += '\nDeletion summary: ' + successCount + ' successful / ' + failCount + ' failed / ' + versionIds.size() + ' total\n';
}
 
// Final summary + email
 
emailBody += '\n';
if (overallSuccess) {
    emailBody += 'OVERALL RESULT: SUCCESS – Flow deactivated and all versions deleted.\n';
} else {
    emailBody += 'OVERALL RESULT: PARTIAL / FAILED\n';
    if (String.isNotBlank(errorSummary)) {
        emailBody += '\nCritical errors:\n' + errorSummary;
    }
}
 
Messaging.SingleEmailMessage mail = new Messaging.SingleEmailMessage();
mail.setToAddresses(recipients);
mail.setSubject('Flow Cleanup Report – ' + flowApiName);
mail.setPlainTextBody(emailBody);
 
try {
    Messaging.sendEmail(new List<Messaging.SingleEmailMessage>{ mail });
    System.debug('Email sent to: ' + String.join(recipients, ', '));
} catch (Exception mailEx) {
    System.debug('Email failed: ' + mailEx.getMessage());
}
 
System.debug('Script execution finished.');
