# 📋 Timesheet App — Dynamics 365

> A full-cycle timesheet management system built on Microsoft PowerApps-Dynamics 365, covering employee submission, team lead review, SLA enforcement, and approval workflow — all within a model-driven app.

---

## 🧭 What Is This?

The **Timesheet App** is a custom Dynamics 365 solution that automates the monthly timesheet lifecycle:

- Employees log working days per project and submit for review
- A Business Process Flow guides records through Submission → Validation → Closure
- Team leads approve or reject with full audit trail
- SLA enforcement escalates overdue reviews automatically

---

## ✨ Features

| Feature | Details |
|---|---|
| **Auto-populated fields** | Month, Working Days, Submission Due Date, Approval Due Date — all set on record creation |
| **Task tracking** | Employees attach tasks with project codes and day counts |
| **Validation on submit** | Reported days must equal working days before submission is allowed |
| **Workflow buttons** | Submit / Approve / Reject — each with business logic, field updates, and BPF transitions |
| **Business Process Flow** | 3-stage BPF: Submission → Validation → Closure |
| **SLA enforcement** | 5-day timer from submission; auto-escalates to *Need an Action* on breach |
| **Ownership reassignment** | On submit → reassigned to Leaders team; on reject → reassigned back to creator |
| **Leaders Dashboard** | Charts and lists restricted to Team Lead role only |
| **Security model** | Custom Team Lead role with scoped privileges |

---
## 🔄 Workflow

```
[Employee]
  Creates Timesheet → adds Tasks → clicks Submit
        │
        ▼
  Validation: Reported Days = Working Days?
  ├── No  → Alert shown, process stops
  └── Yes → Status: Under Approval
             BPF: Submission → Validation
             Owner: Leaders team
             SLA timer starts (5 days)
        │
        ▼
[Team Lead — on Approval Due Date]
  ├── Approve → Status: Approved
  │             BPF: Validation → Closure
  │             Approval Date + Approved By set
  │
  └── Reject  → Rejection Reason required
                Status: Rejected
                BPF: Validation → Submission
                Owner: reassigned to creator

[SLA — if no action within 5 days]
  └── Auto → Status: Need an Action
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Platform | Microsoft Dynamics 365 (On-Premise + UCI) |
| App Type | Model-Driven App (Power Apps) |
| Automation | JavaScript Web Resources + Ribbon Workbench |
| Workflow | Business Process Flow (BPF) |
| SLA | D365 SLA + Power Automate (failure action) |
| Security | Custom Security Role + Owner Team |
| Tooling | XrmToolBox (Ribbon Workbench) |

---

## 🚀 How to Try It

### Prerequisites

- Access to a **Dynamics 365 / Power Apps environment** (online trial or on-premise)
- **System Administrator** or **System Customizer** role
- [Power Platform CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction) installed
- [XrmToolBox](https://www.xrmtoolbox.com/) — for ribbon button configuration

### Steps

#### 1. Clone the Repository

```bash
git clone https://github.com/mohdali300/TimesheetApp-Dynamics365.git
cd TimesheetApp-Dynamics365
```

#### 2. Pack the Solution

```bash
pac solution pack --zipfile Timesheet.zip --folder . --packagetype Unmanaged
```

#### 3. Connect to Your Environment

```bash
pac auth create --url https://[yourorg].crm.dynamics.com
```

#### 4. Import the Solution

```bash
pac solution import --path Timesheet.zip
```

#### 5. Post-Import Configuration

- Assign the **Team Lead** role to your reviewer users
- Add reviewer users to the **Leaders** team
- Verify Status Reason integer values match your environment's field editor
- Activate the **Timesheet Approval SLA** and set it as default
---

## 🧪 Testing the Flow

1. **Create** a new Timesheet record — Month, Working Days, and Due Dates should auto-fill
2. **Add Tasks** via the sub-grid (Timesheet must be saved first) — make sure `#Days` across all tasks equals Working Days
3. **Click Submit** — status changes to *Under Approval*, record owner changes to *Leaders* team
4. **Log in as a Team Lead** → open the timesheet
5. **Approve or Reject** — check Owner field in the form header to confirm reassignment

---

## ⚙️ Security Role — Team Lead

| Entity | Privileges |
|---|---|
| `eja_timesheet` | Create, Read, Write, Assign, Append, AppendTo — Organization |
| `eja_task` | Read, Write, Append, AppendTo — Organization |
| `SLA KPI Instance` | Create, Read, Write, Append, Assign — User |
| `SLA` | Read — Organization |
| `Team` | Read, Append, AppendTo, Assign — Organization |

---

## 📌 Known Limitations & Notes

- Working days exclude **Fridays and Saturdays** (Egyptian work week)
- You can update `Submission Due Date` and `Approval Due Date` in JS based on your business
- BPF stage changes and Status Reason changes are **independent** — both are done explicitly in button JS
- SLA KPI field may not appear in the SLA editor on On-Premise — workaround: enable SLA via the classic customization editor, then republish
- `Approve` and `Reject` buttons are hidden until `Approval Due Date`

---

###### This D365 application requirements authored by **(Ejada Public Information)** for educational purposes - ITI scholarship.
