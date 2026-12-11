
# Enterprise Identity Provisioning and Employee Onboarding

## 1. Project Overview

This project demonstrates the implementation of a structured employee onboarding process across multiple enterprise systems at Halisans Technologies.

As part of the Identity and Access Management (IAM) team, I was responsible for processing employee onboarding requests, provisioning digital identities, assigning role-based access, validating permissions and maintaining provisioning records in accordance with organizational security requirements.

## 2. Project Objectives

- Implement a standardized employee onboarding process.
- Provision user identities across enterprise applications.
- Implement Role-Based Access Control (RBAC).
- Enforce the principle of least privilege.
- Implement secure authentication and MFA where supported.
- Maintain access provisioning and authorization records.
- Ensure compliance with organizational access control policies.
- Process onboarding requests within established SLAs.

## 3. Enterprise Tools and Technologies

| Tool | Purpose |
|---|---|
| Jira Service Management | Service request and ticket management |
| Zoho Mail | Corporate email provisioning |
| Microsoft Entra ID | Identity and access management |
| Microsoft Defender | Endpoint security and threat management |
| Microsoft Sentinel | Security monitoring and incident management |
| Qualys VMDR | Vulnerability management |
| Action1 | Endpoint and patch management |

## 4. Employee Onboarding Workflow

```mermaid
flowchart TD
    A[HR Raises Onboarding Ticket] --> B[IAM Reviews Request]
    B --> C{Access Approved?}
    C -->|No| D[Request Approval]
    D --> C
    C -->|Yes| E[Provision Corporate Identity]
    E --> F[Assign Role-Based Access]
    F --> G[Configure Authentication]
    G --> H[Validate Accounts and Permissions]
    H --> I{Validation Successful?}
    I -->|No| J[Resolve Provisioning Issues]
    J --> H
    I -->|Yes| K[Update Provisioning Register]
    K --> L[Notify Employee]
    L --> M[Close Jira Ticket]
```

## 5. Implementation

### 5.1 Access Request Management

- Received employee onboarding requests through Jira.
- Reviewed employee information and assigned department.
- Identified required enterprise applications.
- Verified access authorization.
- Confirmed applicable onboarding SLAs.

### 5.2 Corporate Email Provisioning — Zoho Mail

- Created corporate email accounts.
- Applied organizational email naming conventions.
- Assigned appropriate email groups.
- Configured initial authentication requirements.
- Validated successful account activation.

### 5.3 Jira Service Management

- Created employee customer portal accounts.
- Assigned appropriate portal access.
- Validated access to authorized service requests.
- Confirmed that employees could submit support tickets.

### 5.4 Microsoft Entra ID

- Created employee identities.
- Assigned department-based security groups.
- Assigned required application access and licenses where applicable.
- Configured authentication requirements.
- Verified MFA registration where required.
- Validated successful user sign-in.

### 5.5 Microsoft Defender

- Assigned authorized security roles.
- Restricted access according to job responsibilities.
- Validated access to permitted security alerts and incidents.
- Verified that unauthorized administrative functions were restricted.

### 5.6 Microsoft Sentinel

- Assigned appropriate Azure RBAC roles.
- Granted access to authorized Sentinel resources.
- Validated access to security incidents and monitoring functions.
- Restricted unauthorized configuration changes.

### 5.7 Qualys VMDR

- Provisioned authorized user accounts.
- Assigned appropriate vulnerability management roles.
- Restricted access according to assigned asset scope.
- Validated access to vulnerability dashboards and reports.

### 5.8 Action1

- Provisioned authorized user accounts.
- Assigned appropriate endpoint management permissions.
- Restricted unauthorized patch deployment and remediation activities.
- Validated effective access permissions.

## 6. Role-Based Access Control

Access was determined using the Halisans Enterprise RBAC and Entitlement Matrix.

| Access Principle | Implementation |
|---|---|
| Least Privilege | Assigned only permissions required for job responsibilities |
| Need-to-Know | Restricted access to authorized information |
| Segregation of Duties | Prevented conflicting responsibilities |
| Access Authorization | Verified approval before provisioning |
| Secure Authentication | Enforced applicable authentication requirements |
| Accountability | Maintained traceable provisioning records |

## 7. Security Control Mapping

| Framework | Control | Description |
|---|---|---|
| ISO 27001:2022 | A.5.15 | Access control |
| ISO 27001:2022 | A.5.16 | Identity management |
| ISO 27001:2022 | A.5.17 | Authentication information |
| ISO 27001:2022 | A.5.18 | Access rights |
| ISO 27001:2022 | A.8.2 | Privileged access rights |
| ISO 27001:2022 | A.8.5 | Secure authentication |
| NIST SP 800-53 | AC-2 | Account management |
| NIST SP 800-53 | AC-3 | Access enforcement |
| NIST SP 800-53 | AC-6 | Least privilege |
| NIST SP 800-53 | IA-2 | Identification and authentication |

## 8. Access Validation

The following validation activities were performed before closing onboarding requests:

- Verified successful account creation.
- Confirmed successful user authentication.
- Verified assigned roles against the entitlement matrix.
- Confirmed MFA compliance where applicable.
- Verified access to authorized applications.
- Confirmed restrictions on unauthorized functions.
- Documented provisioning exceptions and outstanding issues.

## 9. Project Deliverables

| Deliverable | Description |
|---|---|
| Identity Provisioning Register | Record of provisioned employee identities |
| RBAC and Entitlement Matrix | Approved roles and access permissions |
| Jira Onboarding Tickets | Request, authorization and completion records |
| Access Validation Checklist | Verification of assigned permissions |
| Provisioning Evidence | Screenshots and supporting records |
| Onboarding Completion Report | Summary of completed and outstanding requests |

## 10. Project Evidence

### Jira Onboarding Request

![Jira Onboarding](evidence/jira-onboarding.png)

### Zoho Email Provisioning

![Zoho Mail](evidence/zoho-provisioning.png)

### Microsoft Entra ID Provisioning

![Entra ID](evidence/entra-provisioning.png)

### Microsoft Defender Access Assignment

![Defender](evidence/defender-access.png)

### Microsoft Sentinel Access Assignment

![Sentinel](evidence/sentinel-access.png)

### Qualys User Provisioning

![Qualys](evidence/qualys-provisioning.png)

### Action1 User Provisioning

![Action1](evidence/action1-provisioning.png)

## 11. Repository Structure

```text
enterprise-iam-onboarding/
│
├── README.md
│
├── documentation/
│   ├── Identity-Provisioning-Register.xlsx
│   ├── RBAC-Entitlement-Matrix.xlsx
│   ├── Access-Validation-Checklist.xlsx
│   └── Onboarding-Completion-Report.pdf
│
└── evidence/
    ├── jira-onboarding.png
    ├── zoho-provisioning.png
    ├── entra-provisioning.png
    ├── defender-access.png
    ├── sentinel-access.png
    ├── qualys-provisioning.png
    └── action1-provisioning.png
```

## 12. Skills Demonstrated

- Identity Lifecycle Management
- Joiner-Mover-Leaver (JML) Management — Joiner Phase
- User Account Provisioning
- Role-Based Access Control (RBAC)
- Microsoft Entra ID Administration
- Enterprise Application Access Management
- Multi-Factor Authentication
- IT Service Management (ITSM)
- Access Control Validation
- Security Control Mapping
- SLA Management
- Technical Documentation

## 13. Conclusion

This project demonstrates the implementation of enterprise identity provisioning and access management across multiple security and business applications.

The onboarding process supports secure and authorized access to organizational resources while maintaining accountability, traceability and alignment with established security controls.

## 14. Confidentiality

All publicly shared evidence has been sanitized to protect employee information, organizational data, credentials and sensitive system configurations.

