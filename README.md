# Microsoft Sentinel Content Library

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://azure.microsoft.com/en-us/services/microsoft-sentinel/)
[![KQL](https://img.shields.io/badge/KQL-0078D4?style=for-the-badge&logo=azure&logoColor=white)](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

## Overview

A comprehensive Microsoft Sentinel security content library featuring detection rules, workbooks, playbooks, and threat hunting queries. This repository provides enterprise-ready security content for SOC teams, threat hunters, and security analysts using Microsoft Sentinel SIEM/SOAR platform.

### Key Features

- **Analytics Rules**: Custom detection rules for advanced threat scenarios
- **Workbooks**: Interactive dashboards and visualizations for security monitoring
- **Playbooks**: Automated response workflows and SOAR integrations
- **Hunting Queries**: KQL queries for proactive threat hunting
- **Parsers**: Data normalization and enrichment functions
- **Functions**: Reusable KQL functions for common security operations

## Repository Structure

```
sentinel-content-library/
├── analytics-rules/
│   ├── mitre-attack/
│   ├── threat-intelligence/
│   ├── insider-threats/
│   ├── data-exfiltration/
│   └── compliance/
├── workbooks/
│   ├── executive-dashboard/
│   ├── threat-analysis/
│   ├── incident-overview/
│   └── user-behavior/
├── playbooks/
│   ├── incident-response/
│   ├── threat-intelligence/
│   ├── user-management/
│   └── notification/
├── hunting-queries/
│   ├── advanced-threats/
│   ├── lateral-movement/
│   ├── privilege-escalation/
│   └── persistence/
├── parsers/
│   ├── custom-logs/
│   ├── third-party/
│   └── legacy-formats/
├── functions/
│   ├── utility/
│   ├── enrichment/
│   └── analysis/
├── docs/
│   ├── deployment-guide.md
│   ├── hunting-methodology.md
│   └── content-development.md
└── README.md
```

## Quick Start

### Prerequisites
- Microsoft Sentinel workspace with appropriate permissions
- Security Reader/Contributor role in Azure
- KQL query experience recommended
- Logic Apps for playbook deployment

### Deployment

1. **Clone Repository**
   ```bash
   git clone https://github.com/a-ariff/sentinel-content-library.git
   cd sentinel-content-library
   ```

2. **Deploy Analytics Rules**
   - Navigate to Sentinel workspace > Analytics
   - Import rule templates or create custom rules
   - Configure rule parameters and scheduling

3. **Install Workbooks**
   - Go to Sentinel workspace > Workbooks
   - Import workbook JSON files
   - Configure data sources and parameters

## Content Categories

### Detection Rules
- **MITRE ATT&CK Mapped**: Rules aligned with MITRE framework
- **Zero-Day Threats**: Detection for emerging threats
- **Insider Threats**: User behavior analytics and anomaly detection
- **Data Loss Prevention**: Sensitive data exfiltration monitoring

### Threat Hunting
- **Advanced Persistent Threats**: Multi-stage attack detection
- **Living-off-the-Land**: Legitimate tool abuse detection
- **Supply Chain Attacks**: Third-party compromise indicators
- **Cloud Security**: Azure and multi-cloud threat hunting

### Automation & Orchestration
- **Incident Enrichment**: Automated threat intelligence lookup
- **Response Actions**: Containment and remediation workflows
- **Notification Systems**: Multi-channel alert distribution
- **Case Management**: Integrated ticketing and tracking

## Contributing

Contributions welcome! Please review our [Contributing Guidelines](CONTRIBUTING.md) and follow:
- KQL best practices and performance optimization
- MITRE ATT&CK framework alignment
- Proper documentation and testing procedures

## Documentation

- [Deployment Guide](docs/deployment-guide.md)
- [Hunting Methodology](docs/hunting-methodology.md) 
- [Content Development](docs/content-development.md)
- [Microsoft Sentinel Documentation](https://docs.microsoft.com/en-us/azure/sentinel/)

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Support

For questions or support:
- Create an [issue](https://github.com/a-ariff/sentinel-content-library/issues)
- Review [documentation](docs/)
- Check [Microsoft Sentinel community](https://github.com/Azure/Azure-Sentinel)

## Tags

`microsoft-sentinel` `siem` `soar` `security` `kql` `threat-hunting` `analytics-rules` `workbooks` `playbooks` `incident-response`
