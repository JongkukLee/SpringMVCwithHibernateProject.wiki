PCM Export:

After publishing product data in 1WSync, the Catalog Information Notification (CIN) file will be flown to GS1 Canada.

(See the QA Testing files: K:\Technology\QA Library\Product Certification\_GDSN M2M\GDSN M2M\ CP2B\_GDSN\_M2M\_TestInstructions\_V1.4.docx, Images instructions\_V0.5.docx)

PCM Export queries the candidate product information using the stored procedure (BP189), generate ZIP file including the structured XML files, and send the ZIP file to the Brandbank using its API.

Token Information:

//private final String TOKEN = &quot;A4AB016E-861E-411F-B402-4C707BEE5653&quot;; //QA

private final String TOKEN = &quot;1A8FB75F-BF70-4A4C-8533-EADE15B882B7&quot;; // M2M both QA and prod

//1A69952D-F09E-483B-9542-CF1E74650D58 prod CP3

Activity Diagram:

This job service consists of 2 steps.

![](RackMultipart20210219-4-1b3c17s_html_faf563a1f06c7743.png)

**Step0: select the candidates**

Candidate Condition:

| Table | Column | Operation | Value |
| --- | --- | --- | --- |
| DataImageBundleCertificationStatus | Certificationstatus |
 | 6 |
|
 | CertificationType |
 | 4 |
| i\_x\_contentcertificationstatus\_9 | f\_M2MStatus |
 | AuditRequested |
| Tracker | DateUpdated |
 | NULL |
|
 |
 | OR | Less than last updated date in tradeiteminbusinessprocess table |
|
 | outputprocess |
 | 189 |
| tradeiteminbusinessprocess | businessprocessid |
 | 32 |
|
 |
 |
 |
 |

Note:

When needing to go the data back, we can use this queries:

- Certificationstatus

Update cer set cer.certificationstatus = 6

from [EEV1\_ContentCertification].[dbo].[DataImageBundle] b

innerjoin [EEV1\_ContentCertification].[dbo].DataImageBundleCertificationStatus cer

on b.id = cer.BundleId

where DisplayGTIN=&#39;00333355556688&#39;

and CertificationType=4 and certificationstatus=7

- M2MStatus

update s set f\_M2MStatus =&#39;AuditRequested&#39;from

[i\_x\_contentcertificationstatus\_9] s where InstanceNumber=531242

- DateUpdated

update t set DateUpdated =&#39;2021-02-04 14:50:58.290&#39;

from Tracker t where OutputProcess=189 and ItemID=332248

And, we need to confirm if we can select the candidates using the stored procedure, BP189

![](RackMultipart20210219-4-1b3c17s_html_56294f5ec46bfaec.png)

**Step1: generate the XML and ZIP file in the output directory and send the ZIP file to Brandbank**

| Table | Column | Oper | Value |
| --- | --- | --- | --- |
| DataImageBundleCertificationStatus | Certificationstatus |
 | 7 |

Download &quot;org-gs1ca-contentcertification-contentpackage-model&quot; from ECCnet Next Generation

![](RackMultipart20210219-4-1b3c17s_html_ae2b4aac46b99397.png)

Activity Diagram:

![](RackMultipart20210219-4-1b3c17s_html_faf563a1f06c7743.png)

Step0:

Step1:

\&lt;!-- Batch Process Config --\&gt;

\&lt;beanid=_&quot;findCandidates&quot;_class=_&quot;org.gs1ca.contentcertification.pcmexport.batch.FindCandidates&quot;_scope=_&quot;step&quot;_\&gt;

\&lt;propertyname=_&quot;nextGenService&quot;_ref=_&quot;nextGenService&quot;_/\&gt;

\&lt;/bean\&gt;

\&lt;beanid=_&quot;candidateStoreReader&quot;_class=_&quot;org.springframework.batch.item.support.ListItemReader&quot;_scope=_&quot;step&quot;_\&gt;

\&lt;constructor-argref=_&quot;candidateStore&quot;_/\&gt;

\&lt;/bean\&gt;

\&lt;beanid=_&quot;candidateStore&quot;_class=_&quot;org.gs1ca.contentcertification.pcmexport.batch.persistence.CandidateStore&quot;_/\&gt;

\&lt;beanid=_&quot;candidateToTradeItemProcessor&quot;_

class=_&quot;org.gs1ca.contentcertification.pcmexport.batch.CandidateToTradeItemProcessor&quot;_\&gt;

\&lt;propertyname=_&quot;locationId&quot;_value=_&quot;${location.id}&quot;_/\&gt;

\&lt;propertyname=_&quot;processId&quot;_value=_&quot;${process.id}&quot;_/\&gt;

\&lt;propertyname=_&quot;nextGenService&quot;_ref=_&quot;nextGenService&quot;_/\&gt;

\&lt;/bean\&gt;

\&lt;beanid=_&quot;tradeItemBrandbankXMLWriter&quot;_

class=_&quot;org.gs1ca.contentcertification.pcmexport.batch.writer.TradeItemBrandbankXMLWriterImpl&quot;_scope=_&quot;step&quot;_\&gt;

\&lt;propertyname=_&quot;brandbankXMLFileWriterHelper&quot;_ref=_&quot;brandbankXMLFileWriterHelperImpl&quot;_/\&gt;

\&lt;propertyname=_&quot;nextGenService&quot;_ref=_&quot;nextGenService&quot;_/\&gt;

\&lt;propertyname=_&quot;tradeItemToBrandbankXMLConverter&quot;_ref=_&quot;tradeItemToBrandbankXMLConverter&quot;_/\&gt;

\&lt;propertyname=_&quot;brandbankHttpBindingClient&quot;_ref=_&quot;brandbankHttpBindingClient&quot;_/\&gt;

\&lt;propertyname=_&quot;brandbankResponseFileWriterHelper&quot;_ref=_&quot;brandbankResponseFileWriterHelperImpl&quot;_/\&gt;

\&lt;propertyname=_&quot;uploadResponseExtractor&quot;_ref=_&quot;uploadResponseExtractor&quot;_/\&gt;

\&lt;propertyname=_&quot;xmlAgainstXSDValidator&quot;_ref=_&quot;xmlAgainstBrandbankXSDValidator&quot;_/\&gt;

\&lt;propertyname=_&quot;newStartTime&quot;_value=_&quot;#{jobParameters[&#39;newStartTime&#39;]}&quot;_/\&gt;

\&lt;/bean\&gt;