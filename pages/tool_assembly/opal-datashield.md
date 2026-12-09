---
title: DataSHIELD
summary: NFDI4Health supports secure and reproducible federated analysis of sensitive health data through DataSHIELD, providing technical guidance, documentation, and user support.
type: Tool_assembly
type_img: /assets/img/section-icons/tool-assembly.svg
contributors: 
    - Konstantinos Tzanakis
description: Standard Operating Procedure for Installation and Configuration of Opal DataSHIELD in NFDI4Health
permalink: /services/opal-datashield
---

## What is this service?
NFDI4Health provides technical guidance, documentation, and user support for the installation, configuration, and use of Opal/DataSHIELD to facilitate federated analysis of sensitive health data [1].

DataSHIELD is an open-source framework that enables researchers to analyse individual-level data across multiple data sources without transferring or pooling the underlying datasets. Data remain under the control of the respective Data Holding Organisations (DHOs), while researchers can remotely perform statistical analyses and retrieve non-disclosive results [2, 3].

The service supports both Data Holding Organisations in setting up and configuring their local Opal/DataSHIELD servers and researchers in conducting federated statistical analyses.

## Why use this service?
- Enable federated analysis of sensitive health data without transferring individual-level data.
- Facilitate collaborative research across multiple studies, institutions, and data sources.
- Maintain data sovereignty and local control over access to sensitive health data.
- Support compliance with data protection and privacy requirements.
- Reduce technical barriers to the installation, configuration, and use of Opal/DataSHIELD.
- Benefit from standardised documentation, practical guidance, and technical support.
- Promote secure, transparent, and reproducible health data analysis.

## How to access and use the service

### For Data Holding Organisations (DHOs)
NFDI4Health provides a Standard Operating Procedure (SOP) for the installation and configuration of Opal/DataSHIELD servers. The documentation guides DHOs through the technical requirements, installation process, server configuration, and preparation of the infrastructure for federated analysis.

The installation and configuration instructions are available here:

[Standard Operating Procedure for Installation and Configuration of Opal/DataSHIELD (PDF)]({{ '/assets/pdf/opal-datashield/opal-datashield-sop-DHOs.pdf' | relative_url }})

### For researchers
NFDI4Health provides guidance and support throughout the preparation and execution of federated analyses. Analysts and researchers wishing to conduct federated analyses, should identify the relevant studies and obtain the necessary data access approvals from the participating DHOs beforehand. 

For accessing and conducting federated analysis, please refer to "DataSHIELD for Researchers" in [Section II: Existing NFDI4Health training materials](https://nfdi4health.github.io/nfdi4health-knowledge-base/modules#section-ii-existing-nfdi4health-training-materials)

## How it supports FAIR and the research data life cycle
DataSHIELD contributes to the implementation of the FAIR principles by facilitating the controlled analysis and reuse of distributed health data without requiring the transfer of individual-level data.

- **Accessible:** Enables authorised researchers to analyse distributed health data through controlled access mechanisms while maintaining local control over the data.
- **Interoperable:** Facilitates the analysis of datasets from different studies and institutions through a common analytical framework, particularly when combined with data harmonisation.
- **Reusable:** Supports the secondary use of existing health data and promotes reproducibility through documented and reusable analysis workflows.


## Requirements, limitations, and data protection
The use of DataSHIELD requires an operational Opal/DataSHIELD infrastructure at the participating DHOs, appropriate access permissions, and the availability of the relevant datasets. Researchers should have knowledge of R and the statistical methods required for their analyses.

When conducting federated analyses across multiple studies, study-specific variables should be harmonised beforehand to ensure comparability. DataSHIELD does not automatically harmonise datasets.

The available statistical methods depend on the DataSHIELD packages installed on the participating servers and their respective configurations. Certain analyses or statistical outputs may be restricted by disclosure control mechanisms, particularly when working with small sample sizes or rare categories.

DataSHIELD is designed to minimise disclosure risks by keeping individual-level data at the respective DHOs and restricting the information returned to researchers.

All analyses must be conducted in accordance with applicable data protection regulations, ethical approvals, data use agreements, and institutional access policies. Responsibility for authorising access to the datasets remains with the respective DHOs.

## Related training and knowledge base pages
- [DataSHIELD General Resources](https://nfdi4health.github.io/nfdi4health-knowledge-base/modules#section-ii-existing-nfdi4health-training-materials)
- [DataSHIELD for Researchers](https://nfdi4health.github.io/nfdi4health-knowledge-base/modules#section-ii-existing-nfdi4health-training-materials)

## Support and External Resources
For support:

- [NFDI4Health Helpdesk](https://www.nfdi4health.de/en/helpdesk.html)

Official information:

- [NFDI4Health DataSHIELD](https://www.nfdi4health.de/en/service/datashield.html)

## References and attribution

### References

1. Pigeot I, Peters M, Darms J, et al. Advancing FAIR sharing for epidemiological, clinical and public health study data: the German National Research Data Infrastructure (NFDI4Health). Eur J Epidemiol. 2026. [doi:10.1007/s10654-026-01448-5](https://doi.org/10.1007/s10654-026-01448-5)

2. Pinart M, Dotsch A, Schlicht K, et al. Gut Microbiome Composition in Obese and Non-Obese Persons: A Systematic Review and Meta-Analysis. Nutrients. 2021;14(1). [doi:10.3390/nu14010012](https://doi.org/10.3390/nu14010012)

3. Schwedhelm C, Pinart M, Forslund-Startceva SK, et al. Associations of Adiposity With Gut Microbiota Composition Among Adults-Results From a Federated Analysis of Individual Participant Data From Eight European Observational Studies. Obes Rev. 2026:e70106. [doi:10.1111/obr.70106](https://doi.org/10.1111/obr.70106)

### Contributors

The following individuals contributed to the development of the manuals and documentation:

- Konstantinos Tzanakis
- Sofia Maria Siampani
- Carolina Schwedhelm
- Katharina Nimptsch
- Tobias Pischon


## Stewardship and update notes
- **Content steward:** Konstantinos Tzanakis (Max Delbrück Center).
- **Latest substantive update:** 2026-12-03 – Updated the service description, installation and access instructions, FAIR principles, technical requirements, and supporting resources. 
- **How to request a correction:** Contact the [NFDI4Health Helpdesk](https://www.nfdi4health.de/en/helpdesk.html).

## Licensing

The Opal/DataSHIELD documentation provided on this page has been developed within NFDI4Health and is approved for public distribution through the NFDI4Health Knowledge Base.

The PDF document titled as "Standard Operating Procedure for Installation and Configuration of Opal/DataSHIELD" is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license, unless otherwise indicated.

The licences of the underlying software components are independent of the license applicable to this documentation.
