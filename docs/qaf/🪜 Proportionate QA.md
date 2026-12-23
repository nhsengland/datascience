# 🪜 Proportionate QA

*Different projects require different levels of quality assurance depending on their complexity, risk, resource availability, and the criticality of the decision(s) they will support. Determining the right level of QA at the outset ensures proportionality and prevents over- or under-assurance.*

**Success Criteria:** The level of QA required has been assessed and agreed, proportionate to project complexity, risk and impact. Requirements for compliance with any additional assurance processes (e.g. [Business Critical Models](https://nhs.sharepoint.com/sites/X24_DataAnalytics/SitePages/Business%20Critical%20Models.aspx)) have been identified.

* **RED:** No consideration has been given to level of QA required and/or level of planned QA is clearly insufficient or overly burdensome.
* **AMBER:** The planned level of QA is determined and appears appropriate for this project stage, but decision making may not be documented. May not have considered the full lifecycle of the project, including any need for compliance with relevant external standards / authorities.
* **GREEN:** The planned level of QA is appropriate based on the complexity, resources, risk and time associated with the project. There has been consideration of requirements for later stages of product lifecycle, including with respect to external standards / authorities where relevant.

### Good Practice Guidance

| MSC | Good Practice |
| --- | --- |
| MUST | If your project involves creating a model or any significant analysis, it must be submitted to the [Business Critical Model register](https://nhs.sharepoint.com/sites/X24_DataAnalytics/SitePages/Business%20Critical%20Models.aspx). |
| MUST | Determine whether any additional assurance processes will need to be adhered to for the project (see below). |
| MUST | <ul><li>Consider overall level of QA required given project complexity and impact.</li><li>Agree approach with Analytical Quality Assurer and record the decision.</li></ul> |
| MUST | Consider if the tool is [in scope](https://www.gov.uk/government/publications/algorithmic-transparency-recording-standard-mandatory-scope-and-exemptions-policy/algorithmic-transparency-recording-standard-atrs-mandatory-scope-and-exemptions-policy) of requirements of the Algorthmic Transparency Recording Standard (ATRS). |
| MUST | Consider if the tool needs to be registered as [Software as a Medical Device](https://www.gov.uk/government/publications/software-and-artificial-intelligence-ai-as-a-medical-device/software-and-artificial-intelligence-ai-as-a-medical-device) (MHRA). Use the [flow chart](https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/1168485/Medical_device_stand-alone_software_including_apps__including_IVDMDs_.pdf). |
| SHOULD | Use the [triage template](https://nhs.sharepoint.com/:x:/r/sites/ModelQualityAssurance/Shared/NHSE%20QA%20Business%20Critical%20Triage.xlsx?xsdata=MDV8MDJ8dHJhY3kuaGFyZHlAbmhzLm5ldHwzYzExNzBkZTRhYjA0YjVjMzcxZDA4ZGQxZGQ4NjZkMnwzN2MzNTRiMjg1YjA0N2Y1YjIyMjA3YjQ4ZDc3NGVlM3wwfDB8NjM4Njk5NTM3NDQ1MDcxMjAwfFVua25vd258VFdGcGJHWnNiM2Q4ZXlKRmJYQjBlVTFoY0draU9uUnlkV1VzSWxZaU9pSXdMakF1TURBd01DSXNJbEFpT2lKWGFXNHpNaUlzSWtGT0lqb2lUV0ZwYkNJc0lsZFVJam95ZlE9PXwwfHx8&sdata=UE5Mc1piSlp5dll1M3lRNUJwWnpKS1pheGpFeW96WXVWZmRZWm9DV1J6ND0%3d) used in the [Business Critical Model process](https://nhs.sharepoint.com/sites/X24_DataAnalytics/SitePages/Business%20Critical%20Models.aspx) to assess the likelihood and impact of risks. |
| SHOULD | Avoid 'over-assurance' - if the project is exploratory, early-stage, not informing critical decisions then lighter-touch QA may be appropriate to allow rapid delivery and learning. |
| SHOULD | Balance assurance with caveating - if outputs are required urgently then full assurance may not be possible or appropriate. In these cases, be sure that the level of assurance is communicated and that important uncertainties are clearly identified. Take advice from your Analytical Quality Assurer. |

The level of quality assurance must be proportional to the complexity of the project and the impact of the project. The consequences can range from financial loss, to reputational damages and legal challenges. You should consider whether the project is high-profile and/or critical to achieve certain political/organisational goals. These types of projects may get specific scrutiny from senior executives or ministers, extra media attention, or even have specific legislation. Also consider if the project is potentially contentious or relates to 'hot' political issues - for example, handling of personal primary care data, gender identity, eligibility for NHS care for different communities.

#### Supporting guidance:

How to run an Analytical Quality Assurance Meeting _(internal Confluence link)_

[Introduction to Quality Assurance](./guidance/Introduction%20to%20Quality%20Assurance.md)

[Model Quality Assurance and Business Critical Models](./guidance/Model%20Quality%20Assurance%20and%20Business%20Critical%20Models.md)

#### **Key standards all projects must consider**

* If your project involves creating a model or any significant analysis, it must be submitted to the [Business Critical Model register](https://nhs.sharepoint.com/sites/X24_DataAnalytics/SitePages/Business%20Critical%20Models.aspx) as soon as possible, regardless of your triage assessment. If deemed Business Critical, you will need to complete and submit the [QA Review Framework template](https://nhs.sharepoint.com/:x:/r/sites/ModelQualityAssurance/Shared/NHSE%20Model%20QA%20Template.xlsm).
* Any outputs that will have a clinical impact must undergo a clinical assurance process. You will also need to consider whether the output is classified as a [medical device](https://www.hra.nhs.uk/planning-and-improving-research/research-planning/how-were-supporting-data-driven-technology/overview-legal-requirements-using-health-and-care-data-development-and-deployment-data-driven-technologies/4-checklist-standards-codes-and-approvals/#three) and will need to be regulated by the MHRA.
* The [Algorithmic Transparency Recording Standard (ATRS) template](https://www.gov.uk/government/collections/algorithmic-transparency-recording-standard-hub) should be completed for any algorithmic tools which:
    + Have a significant influence on a decision-making process with public effect
    + Directly interact with the general public
* It's not common with our projects, but if you're producing any official statistics you should check and follow the [Code of Practice for Statistics](https://osr.statisticsauthority.gov.uk/the-code-of-practice-for-statistics/)

**Possible Evidence:**

* completed Business Critical Models triage template.
* record of conclusions from following the MHRA SaaMD flow chart.
* record of conclusions from reviewing ATRS scope requirements.
* note of discussion with your AQA reviewer.