# Streamlined Modular Certification Process 

Under [State Medicaid Director Letter (SMDL) #22-001](https://www.medicaid.gov/federal-policy-guidance/downloads/smd22001.pdf), issued April 14, 2022, states may request 75% enhanced Federal Financial Participation (FFP) for operations of Mechanized Claims Processing and Information Retrieval Systems (MCPIRS) and Automatic Data Processing (ADP) systems, including Eligibility and Enrollment systems, approved by CMS. 

To qualify, states must follow the [Streamlined Modular Certification (SMC) process](https://www.medicaid.gov/medicaid/data-and-systems/downloads/smc-certification-guidance.pdf) for Medicaid Enterprise Systems (MES).

This page supplements, but does not replace, the SMC Guidance. It provides practical information to help states prepare for and navigate the certification process.

## Advance Planning Documents
The Advance Planning Document (APD) is the starting point for SMC. It should identify the applicable Conditions for Enhanced Funding (CEF), CMS-required outcomes, state-specific outcomes, and metrics. These elements carry forward throughout the certification process.

After CMS approves the APD -- and before the state releases a Request for Proposal (RFP) --the state should transfer the approved outcomes and metrics to the [SMC Intake Form Template](https://www.medicaid.gov/medicaid/data-and-systems/downloads/intake-form.xlsx) Template. The state should then review the draft with the MES Certification Team and add a preliminary evidence list to the CEF, Outcomes and Metrics, and Required Artifacts tabs. For each item marked not applicable, explain why it does not apply to the module. Keep the Intake Form current throughout the project. See the [Intake Form Guidance](../Intake Form/) for detailed instructions.

## Entry Criteria 
States must satisfy the entry criteria before CMS can conduct an Operational Readiness Review (ORR) or Certification Review (CR). A state may request a review at any time, but CMS will only conduct review if the required materials are submitted, and the MES Certification Team confirms that the entry criteria are met.

**Important:** Meeting the entry criteria allows CMS to schedule the review; it does not complete the review-readiness process. At least two weeks before the ORR or CR, the state must upload the latest versions of all applicable documents to the [CMS-designated repository](../Box/) for evaluation by the MES Certification Team.

### ORR Entry Criteria

|   | ORR Entry Criteria | State Response (CMS Box File Location & File Name) |
| ----- | ----- | ----- |
| 1. | **Proposed ORR date.** CMS will tentatively schedule a date and will confirm the review after the state meets all entry criteria. If the criteria are not met at least three weeks before the review, CMS will not be able to complete the review. |   |
| 2. | **Latest draft SMC Intake Form.** Use the current template, include every CMS-required outcome for the applicable module or modules, and explain each item marked not applicable, including CEF, outcomes, and required artifacts. |   |
| 3. | Go-live Date |   |
| 4. | User Acceptance Testing (UAT) Completion Date* [(MES Testing Guidance Framework)](https://www.medicaid.gov/medicaid/data-and-systems/downloads/mes-testing-guidance-framework.pdf) |   |
| 5. | Independent Third-Party Security and Privacy Assessment Report (SAR)*^ |   |
| 6. | Independent Third-Party Penetration Test Results*^ |   |
| 7. | For Eligibility & Enrollment modules: Authority to Connect (ATC) to the CMS Hub approval letter |   |
| 8. | **Plan of Action and Milestones (POA&M).** Report the current status of all vulnerabilities, regardless of risk level, identified through the SAR, penetration testing, vulnerability scans, or disaster recovery testing. Track closed findings for at least one year. **Resolve all critical vulnerabilities before scheduling the review whenever possible.** A state requesting a date with unresolved critical items must submit a mitigation or remediation plan using the recommended risk-acceptance template in Attachment D of the [CMS Information Security Plan of Action and Milestones (POA&M) Procedure.](https://www.cms.gov/files/document/poamprocedurepdf) |   |

\* Final testing results are preferred. At minimum, provide the anticipated completion date and upload the results at least two weeks before the review.
^ The assessment or test must have occurred within two years of the ORR date. Measure the two-year period from the assessment date, not the final report publication date and ensure that it covers the period of the final CR review.

### CR Entry Criteria

|   | CR Entry Criteria | State Response (CMS Box File Location & File Name) |
| ----- | ----- | ----- |
| 1. | **Proposed CR date.** CMS will tentatively schedule a date for the CR and will confirm the review after the state meets all entry criteria. If the criteria are not met at least three weeks before the review, CMS will not be able to complete the review. |   |
| 2. | **Requested retroactive certification or system approval date.** Provide the date the state intends to include in the Certification Request Letter, typically the system implementation (go-live) date. |   |
| 3. | **Latest draft SMC Intake Form.** Use the current template, include ORR adjudications and every CMS-required outcome for the applicable module or modules, and explain each item marked not applicable, including CEF, outcomes, and required artifacts. |   |
| 4. | **Operational Report Workbook.** Include metrics data from the go-live date through the most recently completed month. |   |
| 5. | Independent Third-Party Security and Privacy Assessment Report (SAR)* |   |
| 6. | Independent Third-Party Penetration Test Results* |   |
| 7. | For the Eligibility & Enrollment Module: Authority to Connect (ATC) to the CMS Hub approval letter |   |
| 8. | **Plan of Action and Milestones (POA&M).** Report the current status of all vulnerabilities, regardless of risk level, identified through the SAR, penetration testing, vulnerability scans, or disaster recovery testing. Track closed findings for at least one year. **Resolve all critical vulnerabilities before scheduling the review whenever possible.** A state requesting a date with unresolved critical items must submit a mitigation or remediation plan using the recommended risk-acceptance template in Attachment D of the [CMS Information Security Plan of Action and Milestones (POA&M) Procedure.](https://www.cms.gov/files/document/poamprocedurepdf) |   |
| 9. | **Certification Request Letter.** Use the template in the MES Certification Repository and email the completed letter to <MES.Certification@cms.hhs.gov> with a copy to your MES State Officer. ([Certification Request Letter](../Sample_SMC-Certification_Request_Letter_Template.docx)) |   |
| 10. | **System Acceptance Letter.** Use the template in the MES Certification Repository. ([System Acceptance Letter](../SMC%20System%20Acceptance%20Letter%20Sample_v2.docx)) |   |
| 11. | T-MSIS Outcomes-Based Assessment (OBA) Compliance | The MES Certification Team will connect with the CMS T-MSIS team to get confirmation via email that the State and system being certified meet all OBA compliance requirements. |

\* The assessment or test must have occurred within two years of the CR date. Measure the two-year period from the assessment date, not the final report publication date. 

## Operational Readiness Review (ORR)

The ORR activities follow the entry criteria and high-level timeline described below. See the [SMC Guidance](https://www.medicaid.gov/medicaid/data-and-systems/downloads/smc-certification-guidance.pdf) for complete requirements and expectations.  

<img src="ORR.png" width="100%" alt="A timeline of events leading up to the Operational Readiness Review and post-review">

## Certification Review (CR)

The CR activities follow the entry criteria and high-level timeline described below. See the SMC Guidance for complete requirements and expectations.   

<img src="CR.png" width="100%" alt="A timeline of events leading up to the Certification Review and post-review">

## Operational Reporting
Once a system is in production, the state must begin to regularly report metrics that show whether the system meets applicable requirements and intended outcomes. Reporting begins after go-live and before the CR and continues for as long as the state claims enhanced funding for the MES solution. Submit metrics to CMS using the required Operational Report Workbook and the applicable reporting cadence. For current requirements and submission instructions, see [Metrics and Ongoing Reporting](../Ongoing Reporting/Overview/). 

## Best Practices/Tips

- In the SMC Intake Form evidence columns, enter the exact file name used in the CMS-designated repository. Do not use hyperlinks.
- Use existing project documentation—such as Design, Development, and Implementation (DDI) deliverables—as evidence and required artifacts whenever appropriate. Do not create separate evidence package unless CMS requests updated or additional documentation.
- **Plan early for Transformed Medicaid Statistical Information System (T-MSIS) requirements.**
    - Discuss with CMS State Officer and DIS whether the T-MSIS large system enhancement (LSE) Standard Operating Procedure (SOP) applies. If it does, state should account for the required artifacts and testing in the review schedule.
    - If the LSE SOP does not apply, the state should obtain written confirmation from the CMS DIS State Liaison.
    - If the LSE SOP applies, include its artifact and testing timelines in the project schedule. 
- Include all testing activities and milestones in the state project plan.
- For an E&E review, provide the most recent Authority to Connect (ATC) approval letter for the CMS Hub in addition to the CEF evidence.
- Document operational procedures before operational readiness testing so the state can test and refine them before go-live.
- For agile or phased implementations, work with the MES Certification Team to determine the appropriate timing for the ORR and CR. Map each phase to the applicable CMS-required and state-specific outcomes to support that decision.
- Develop a Master Test Plan at the start of the DDI phase using the [MES Testing Guidance Framework](https://www.medicaid.gov/medicaid/data-and-systems/downloads/mes-testing-guidance-framework.pdf).
- Use the sample agendas on the [Templates](../Templates/) page or use a state template that covers all required topics.
- Include the relevant program, business operations, technical, and subject matter experts in each review.
- Before changing metrics, discuss the proposed updates with the CMS MES State Officer and submit an updated APD.


## Resources

- [SMDL # 22-001](https://www.medicaid.gov/federal-policy-guidance/downloads/smd22001.pdf), released on April 14, 2022
- [SMC Guidance](https://www.medicaid.gov/medicaid/data-and-systems/downloads/smc-certification-guidance.pdf)
- [Code of Federal Regulations](https://www.ecfr.gov/current/title-42/chapter-IV/subchapter-C/part-433)
- [Writing a Good Outcome Statement](../writing-outcome-statements.md)
- [Templates](../Templates/)
- [Metrics and Ongoing Reporting](../Ongoing Reporting/Overview/)
- [CEF Example Evidence, Tips, and Best Practices](../Conditions for Enhanced Funding/CEF Tips/)
- [SMC Intake Form Guidance](../Intake Form/)
- [Medicaid Enterprise Systems Testing Guidance Framework](https://www.medicaid.gov/medicaid/data-and-systems/downloads/mes-testing-guidance-framework.pdf)
- [Using CMS-designated Repository (Box)](../Box/)
- [SMC Kickoff](../SMC%20Kickoff%20Deck.pptx)

## References

- [SMDL #02-005 Attachment A: An APD Guidance Document. April 4, 2002](https://www.medicaid.gov/Federal-Policy-Guidance/downloads/smd040402.pdf) (page 18)
- [Medicaid and CHIP Frequently Asked Questions (FAQs) Advanced Planning Documents (APD) for System Development Associated with 1115 Demonstrations June 13, 2019](https://www.medicaid.gov/federal-policy-guidance/downloads/faq061319.pdf)
- [SMD # 16-009 Mechanized Claims Processing and Information Retrieval Systems – APD Requirements June 27, 2016](https://www.medicaid.gov/federal-policy-guidance/downloads/smd16009.pdf)
- [SHO #25-003 Streamlining Medicaid Enterprise Systems (MES) Templates to Improve Monitoring and Oversight to Ensure Fiscal Integrity](https://www.medicaid.gov/federal-policy-guidance/downloads/sho25003.pdf)
- [Transformed Medicaid Statistical Information System (T-MSIS)](https://www.medicaid.gov/medicaid/data-systems/macbis/transformed-medicaid-statistical-information-system-t-msis/index.html)
- [T-MSIS LSE SOP](../TMSIS%20Reporting%20Impacts%20SOP%20V1.4%20LSE%20SOP.pdf)
