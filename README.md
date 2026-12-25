
<h1>Hi, I'm Abhijeet 👋</h1>

<h3>Cybersecurity Professional | Endpoint & Microsoft Security Engineering | AI Security Builder | Security Automation</h3>

<p>
I’m a cybersecurity professional focused on endpoint security, Microsoft security engineering,
security operations, cloud and identity security, SaaS security, vulnerability risk management,
incident investigation, security assurance, and AI-assisted analyst workflows.
</p>

<p>
I build practical security engineering solutions that combine endpoint verification, security monitoring,
deterministic security logic, enterprise automation, local AI models, evidence analysis, risk prioritization,
dashboards, reporting, and human-in-the-loop decision support.
</p>

<p>
My focus is on bridging the gap between security policy, effective enforcement, operational visibility,
and measurable security outcomes.
</p>

<hr>

<h2>🚀 Featured Security Engineering Projects</h2>

<h3>ESAF — Endpoint Security Assurance Framework</h3>

<p>
<b>Read-only Windows endpoint security assurance and post-deployment verification framework for Microsoft security controls.</b>
</p>

<p>
ESAF is an Endpoint Security Assurance Framework built to independently verify that expected Windows security controls
are actually present and healthy on the endpoint rather than assuming successful policy deployment means effective enforcement.
Microsoft Defender and Intune remain the native management planes; ESAF independently observes selected effective local state.
</p>

<ul>
  <li>14 read-only endpoint security verification probes</li>
  <li>MDE onboarding and SENSE service health validation</li>
  <li>Defender AV, real-time protection, Network Protection, and Tamper Protection checks</li>
  <li>Firewall, BitLocker, TPM, Secure Boot, visible exclusions, and ASR inventory validation</li>
  <li>PASS / FAIL / REVIEW / PENDING assurance results</li>
  <li>Protected point-in-time evidence and assessment history for drift investigation</li>
  <li>Intune Win32 deployment in SYSTEM context with no permanent agent</li>
  <li>Optional Intune Custom Compliance integration for approved assurance use cases</li>
  <li>Read-only Microsoft policy intent reconciliation proof of concept</li>
  <li>Sanitized support-evidence export for authorized troubleshooting</li>
</ul>

<p>
  <b>Technologies:</b> PowerShell, Microsoft Defender for Endpoint, Microsoft Intune, Windows Security, Microsoft Graph
</p>

<p>
  <a href="https://github.com/AByteOffset/endpoint-security-assurance-framework">Repository</a> |
  <a href="https://github.com/AByteOffset/endpoint-security-assurance-framework/releases">Releases</a>
</p>

<br>

<h3>LicenseGuard — Microsoft 365 License Change Monitoring & Governance</h3>

<p>
<b>Automated Microsoft 365 user license change monitoring, audit visibility, and governance notification framework.</b>
</p>

<p>
LicenseGuard is a production-tested security and governance automation project designed to improve visibility into
Microsoft 365 user license changes. It addresses the operational gap between native security alerts and actionable
license change notifications by transforming audit activity into structured, human-readable information for IT
administrators and security teams.
</p>

<p>
The framework helps organizations identify license assignments, removals, and modifications, understand who initiated
a change, and maintain operational awareness of licensing changes that may affect security capabilities, compliance
coverage, user access, and licensing costs.
</p>

<ul>
  <li>Automated Microsoft 365 user license change monitoring</li>
  <li>Microsoft Defender for Cloud Apps activity-based detection</li>
  <li>Microsoft 365 audit activity processing and enrichment</li>
  <li>License assignment, removal, and modification visibility</li>
  <li>Identification of affected users and initiating administrators</li>
  <li>Microsoft license SKU GUID resolution into human-readable product names</li>
  <li>Microsoft license catalog containing 620 SKU entries</li>
  <li>Power Automate and Office Scripts-based processing</li>
  <li>Structured email notifications for IT and security teams</li>
  <li>Support for operational license governance and change accountability</li>
  <li>Automated repository validation through GitHub Actions</li>
  <li>Beginner-friendly deployment documentation for independent organizational adoption</li>
  <li>Production-tested workflow with independent cross-tenant validation planned</li>
</ul>

<p>
  <b>Technologies:</b> Microsoft Defender for Cloud Apps, Microsoft 365, Microsoft Entra ID,
  Power Automate, Office Scripts, TypeScript, Microsoft Audit Logs, GitHub Actions
</p>

<p>
  <a href="https://github.com/AByteOffset/LicenseGuard">Repository</a> |
  <a href="https://github.com/AByteOffset/LicenseGuard/blob/main/docs/deployment.md">Deployment Guide</a> |
  <a href="https://github.com/AByteOffset/LicenseGuard/releases">Releases</a>
</p>

<br>

<h3>TraceAI Engine — Local-first AI SOC Investigation Platform</h3>

<p>
<b>AI-assisted SOC investigation, evidence correlation, triage, and human-reviewed reporting.</b>
</p>

<p>
TraceAI Engine is a local-first AI security investigation workspace for SOC workflows. It combines deterministic SOC logic,
Ollama-powered local LLM workflows, RAG-style case context retrieval, AI-assisted triage, evidence correlation,
interactive relationship graphs, MITRE ATT&CK mapping, KQL pivots, and Markdown/PDF incident reporting.
</p>

<ul>
  <li>Local LLM workflows using Ollama</li>
  <li>RAG-style SecOps Copilot over local case context and playbooks</li>
  <li>AI-assisted phishing and endpoint evidence triage</li>
  <li>Deterministic IOC and entity extraction</li>
  <li>Threat-intelligence enrichment workflows</li>
  <li>Interactive evidence relationship graph using PyVis / NetworkX</li>
  <li>MITRE ATT&CK mapping and KQL pivot generation</li>
  <li>Missing-evidence analysis for analyst validation</li>
  <li>Human-reviewed incident reports with guardrails</li>
  <li>Local-first design to reduce unnecessary exposure of sensitive investigation data</li>
</ul>

<p>
  <b>Technologies:</b> Python, Ollama, Local LLMs, RAG, NetworkX, PyVis, KQL, MITRE ATT&CK, ReportLab
</p>

<p>
  <i>Repository currently private while the project is being refined.</i>
</p>

<br>

<h3>RiskWeaver AI — Agentic Cyber Risk Reduction Platform</h3>

<p>
<b>Local-first cyber risk prioritization, remediation planning, SLA tracking, and governance workflow platform.</b>
</p>

<p>
RiskWeaver AI is a local-first cyber risk platform focused on turning raw security findings into prioritized remediation
decisions. It combines vulnerability findings with asset criticality, exposure, attack paths, control gaps, business context,
risk decisions, and remediation SLA data to help teams decide what should be fixed first.
</p>

<ul>
  <li>Risk scoring and prioritization</li>
  <li>Asset and finding risk queue</li>
  <li>Attack-path visualization</li>
  <li>Control-gap analysis</li>
  <li>Remediation SLA and task tracking</li>
  <li>Risk acceptance, exception, and governance workflows</li>
  <li>Approval gates and audit history</li>
  <li>Agentic risk reduction planning</li>
  <li>Simulated risk reduction</li>
  <li>Local AI-assisted planning and reporting</li>
  <li>Human-in-the-loop controls</li>
</ul>

<p>
  <b>Technologies:</b> Python, FastAPI, Next.js, TypeScript, Local LLMs, Ollama, Risk Analytics
</p>

<p>
  <i>Repository currently private while the project is being refined.</i>
</p>

<hr>

<h2>🛡️ Cybersecurity Projects</h2>

<h3>Identity & Cloud Security</h3>

<ul>
  <li>
    <b>Federated Identity Management with Okta and Azure AD / Entra ID</b><br>
    <a href="https://github.com/MarikalAbhijeet/Okta-EntraID_Project">Walkthrough</a>
  </li>

  <li>
    <b>Cloud-Driven Website Transformation with AWS</b><br>
    <a href="https://github.com/MarikalAbhijeet/AWS-MigrationCloud">Walkthrough</a>
  </li>
</ul>

<h3>Offensive Security & Vulnerability Assessment</h3>

<ul>
  <li>
    <b>Penetration Testing and Security Enhancement Project</b><br>
    <a href="https://github.com/MarikalAbhijeet/PentestReport">Walkthrough</a>
  </li>

  <li>
    <b>Windows Privilege Escalation with Local Potato</b><br>
    <a href="https://github.com/MarikalAbhijeet/Localpotatoexploit">Walkthrough</a>
  </li>
</ul>

<h3>Malware Analysis & Digital Forensics</h3>

<ul>
  <li>
    <b>Advanced Malware Analysis and Digital Forensics</b><br>
    <a href="https://github.com/MarikalAbhijeet/DigitalForensics">Walkthrough</a>
  </li>

  <li>
    <b>WannaCry Ransomware Reverse Engineering</b><br>
    <a href="https://github.com/MarikalAbhijeet/WannacryVirus-reverse">Walkthrough</a>
  </li>
</ul>

<h3>Computer Vision / Security-adjacent Projects</h3>

<ul>
  <li>
    <b>Biometrics Facial Recognition using OpenCV</b><br>
    <a href="https://github.com/MarikalAbhijeet/Biometrics-Facial-RecognitionOpenCV">Walkthrough</a>
  </li>
</ul>

<hr>

<h2>🧠 Technical Focus Areas</h2>

<h3>Endpoint Security & Assurance</h3>

<ul>
  <li>Microsoft Defender for Endpoint and Defender XDR</li>
  <li>Endpoint hardening and endpoint security assurance</li>
  <li>MDE onboarding, sensor health, troubleshooting, and response</li>
  <li>Endpoint policy verification and configuration drift investigation</li>
  <li>Attack Surface Reduction and endpoint protection controls</li>
  <li>Microsoft Intune, Autopilot, and endpoint compliance</li>
  <li>Endpoint evidence analysis and PowerShell investigation</li>
</ul>

<h3>Microsoft Security, Identity & SaaS Governance</h3>

<ul>
  <li>Microsoft Defender for Cloud Apps and SaaS security monitoring</li>
  <li>Microsoft Entra ID and Conditional Access</li>
  <li>Microsoft Purview, Data Loss Prevention, and Information Protection</li>
  <li>Microsoft 365 security and license change governance</li>
  <li>Audit activity monitoring and security event enrichment</li>
  <li>Identity federation, Okta, SSO, and MFA</li>
  <li>Microsoft Graph and enterprise security automation</li>
  <li>Cross-platform SaaS security integration</li>
</ul>

<h3>Security Operations & Incident Investigation</h3>

<ul>
  <li>EDR, XDR, SIEM, and security operations</li>
  <li>Microsoft Sentinel, Splunk, and KQL</li>
  <li>Incident investigation, evidence review, and reporting</li>
  <li>Threat intelligence and IOC analysis</li>
  <li>MITRE ATT&CK and adversary behavior analysis</li>
  <li>Malware analysis, DFIR, and threat investigation</li>
  <li>SOC automation and analyst decision support</li>
</ul>

<h3>AI Security & Cyber Risk Engineering</h3>

<ul>
  <li>AI security engineering and local LLM workflows</li>
  <li>Retrieval-augmented generation for security operations</li>
  <li>Deterministic security logic and AI-assisted analysis</li>
  <li>Agentic security workflows with human approval</li>
  <li>Vulnerability management and risk-based remediation</li>
  <li>Attack-path analysis and security control-gap assessment</li>
  <li>Cloud security and infrastructure hardening</li>
  <li>Security dashboards, governance, and reporting</li>
</ul>

<hr>

<h2>🧰 Tech Stack</h2>

<p>
  <b>Languages & Frameworks:</b><br>
  Python, PowerShell, TypeScript, JavaScript, FastAPI, Next.js, Streamlit
</p>

<p>
  <b>Microsoft Security & Management:</b><br>
  Microsoft Defender for Endpoint, Microsoft Defender XDR, Microsoft Defender for Cloud Apps,
  Microsoft Defender for Office 365, Microsoft Sentinel, Microsoft Purview, Microsoft Intune,
  Microsoft Entra ID, Microsoft 365, Microsoft Graph, KQL
</p>

<p>
  <b>Security & Cloud:</b><br>
  Azure, AWS, Okta, Splunk, CrowdStrike Falcon, Nessus, Qualys, Google Workspace
</p>

<p>
  <b>AI & Security Engineering:</b><br>
  Ollama, Local LLMs, RAG, Agentic Workflows, NetworkX, PyVis, ReportLab
</p>

<p>
  <b>Automation & Integration:</b><br>
  Power Automate, Office Scripts, Microsoft Graph API, REST APIs,
  PowerShell Automation, GitHub Actions, Git
</p>

<p>
  <b>Endpoint & Investigation:</b><br>
  Windows Security, Defender AV, ASR, Network Protection, Tamper Protection, BitLocker,
  TPM, Secure Boot, Sysinternals, Wireshark, Event Viewer
</p>

<hr>

<h2>📜 Certifications</h2>

<ul>
  <li>CompTIA Security+</li>
  <li>Security Blue Team Level 1</li>
  <li>Palo Alto Cortex XSOAR Engineer</li>
  <li>Microsoft Copilot for Security Ninja</li>
</ul>

<hr>

<h2>🎓 Education</h2>

<p>
  <b>Master of Engineering in Cybersecurity</b><br>
  University of Maryland, College Park
</p>

<p>
  <b>Bachelor of Technology in Computer Science</b><br>
  Specialization in Information Security
</p>

<hr>

<h2>📌 Current Focus</h2>

<ul>
  <li>Building endpoint security assurance and validation workflows around Microsoft Defender and Intune</li>
  <li>Improving MDE troubleshooting, endpoint visibility, and security-control validation</li>
  <li>Developing Microsoft 365 security monitoring and license governance automation</li>
  <li>Improving SaaS security visibility and cross-platform security integrations</li>
  <li>Building data protection and information governance workflows using Microsoft Purview</li>
  <li>Building local-first AI tools for cybersecurity operations</li>
  <li>Improving SOC investigation and analyst decision-support workflows</li>
  <li>Developing cyber risk reduction and remediation planning systems</li>
  <li>Creating reusable security engineering frameworks with community-ready deployment documentation</li>
  <li>Applying AI safely with human approval and local data guardrails</li>
</ul>

<hr>

<h2>🔧 Engineering Principles</h2>

<ul>
  <li><b>Verify, don't assume:</b> Validate effective security controls rather than relying solely on deployment status.</li>
  <li><b>Security by design:</b> Prioritize least privilege, read-only access where appropriate, and safe operational defaults.</li>
  <li><b>Evidence-driven decisions:</b> Build security workflows around observable evidence and reproducible results.</li>
  <li><b>Automation with accountability:</b> Reduce manual effort while preserving visibility, auditability, and human oversight.</li>
  <li><b>Responsible AI:</b> Combine deterministic security logic with AI-assisted analysis rather than replacing analyst judgment.</li>
  <li><b>Community accessibility:</b> Build documented, maintainable, and reproducible security solutions that others can adopt.</li>
</ul>

<hr>

<p>
  <b>Building practical security engineering solutions across endpoint assurance, Microsoft security,
  enterprise automation, AI-assisted investigation, and cyber risk reduction.</b>
</p>
