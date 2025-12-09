# Urban Engineering Timesheets - User Guide Flow Diagrams

This document provides visual flow diagrams for all user journeys in the Urban Engineering Timesheets application.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Getting Started](#2-getting-started)
   - [Login](#21-login)
   - [Registration](#22-registration)
   - [Password Reset](#23-password-reset)
3. [Employee Guide](#3-employee-guide)
   - [Dashboard Overview](#31-dashboard-overview)
   - [Creating Time Entries (Timer)](#32-creating-time-entries-timer)
   - [Creating Time Entries (Manual)](#33-creating-time-entries-manual)
   - [Managing Your Timesheets](#34-managing-your-timesheets)
   - [Viewing Reports](#35-viewing-reports)
   - [Profile Settings](#36-profile-settings)
4. [Manager Guide](#4-manager-guide)
   - [Project Management](#41-project-management)
   - [Task Management](#42-task-management)
   - [Template Management](#43-template-management)
   - [User Management](#44-user-management)
   - [Team Timesheet Management](#45-team-timesheet-management)
   - [Reports & Exports](#46-reports--exports)
5. [Navigation Reference](#5-navigation-reference)
6. [Quick Reference Card](#6-quick-reference-card)

---

## 1. System Overview

The system supports two user roles with different access levels:

```mermaid
flowchart TB
    subgraph system["Urban Engineering Timesheets"]
        Start([User Visits App]) --> Auth{Authenticated?}
        Auth -->|No| LoginPage[Login Page]
        Auth -->|Yes| RoleCheck{User Role}

        LoginPage --> Login[Enter Credentials]
        Login --> RoleCheck

        RoleCheck -->|MANAGER| ManagerDash[Dashboard]
        RoleCheck -->|EMPLOYEE| EmpTimesheets[Your Timesheets]

        subgraph manager["Manager Access"]
            ManagerDash --> Projects[Projects]
            ManagerDash --> Users[Users]
            ManagerDash --> AllTS[All Timesheets]
            ManagerDash --> Templates[Templates]
            ManagerDash --> MgrReports[Reports]
        end

        subgraph employee["Employee Access"]
            EmpTimesheets --> Timer[Timer]
            EmpTimesheets --> Manual[Manual Entry]
            EmpTimesheets --> History[History]
            EmpTimesheets --> EmpReports[Reports]
            EmpTimesheets --> Profile[Profile]
        end
    end

    style manager fill:#fff3e0,stroke:#ff9800
    style employee fill:#e3f2fd,stroke:#2196f3
```

### Role Permissions Summary

| Feature | Employee | Manager |
|---------|:--------:|:-------:|
| View Dashboard | Yes | Yes |
| Track Own Time | Yes | Yes |
| View Own Timesheets | Yes | Yes |
| View Own Reports | Yes | Yes |
| Manage Profile | Yes | Yes |
| View All Timesheets | - | Yes |
| Manage Projects | - | Yes |
| Manage Tasks | - | Yes |
| Manage Templates | - | Yes |
| Manage Users | - | Yes |
| Create Entries for Others | - | Yes |

---

## 2. Getting Started

### 2.1 Login

**Route:** `/auth/login`

```mermaid
flowchart TD
    A[Visit Login Page] --> B[Enter Username]
    B --> C[Enter Password]
    C --> D[Click Login]
    D --> E{Valid Credentials?}
    E -->|No| F[Show Error Message]
    F --> B
    E -->|Yes| G{Check User Role}
    G -->|MANAGER| H[Redirect to Dashboard]
    G -->|EMPLOYEE| I[Redirect to Timesheets]

    H --> J([Start Using App])
    I --> J

    style F fill:#ffebee,stroke:#f44336
    style J fill:#e8f5e9,stroke:#4caf50
```

**Steps:**
1. Navigate to the login page
2. Enter your username
3. Enter your password
4. Click the "Login" button
5. You will be redirected based on your role:
   - **Managers** → Dashboard
   - **Employees** → Your Timesheets

---

### 2.2 Registration

**Route:** `/auth/register`

```mermaid
flowchart TD
    A[Visit Registration Page] --> B[Fill Registration Form]

    subgraph form["Registration Form"]
        B --> B1[Username]
        B1 --> B2[Email]
        B2 --> B3[First & Last Name]
        B3 --> B4[Cellphone]
        B4 --> B5[ID Number]
        B5 --> B6[Password]
        B6 --> B7[Confirm Password]
    end

    B7 --> C[Click Register]
    C --> D{Form Valid?}
    D -->|No| E[Show Validation Errors]
    E --> B
    D -->|Yes| F[Account Created]
    F --> G[Receive Confirmation Email]
    G --> H[Wait for Admin to Assign Role]
    H --> I[Login with Credentials]

    style form fill:#f5f5f5,stroke:#9e9e9e
    style F fill:#e8f5e9,stroke:#4caf50
```

**Password Requirements:**
- Minimum 8 characters
- At least one uppercase letter
- At least one digit
- At least one special character

**Steps:**
1. Click "Create Account" on login page
2. Fill in all required fields
3. Create a strong password meeting the requirements
4. Click "Register"
5. Check your email for confirmation
6. Wait for a manager to assign your role
7. Login with your credentials

---

### 2.3 Password Reset

**Routes:** `/auth/password-reset-request` → `/auth/password-reset/:key`

```mermaid
flowchart TD
    A[Click Forgot Password] --> B[Enter Username]
    B --> C[Click Request Reset]
    C --> D[Check Email]
    D --> E[Click Reset Link]
    E --> F[Enter New Password]
    F --> G[Confirm New Password]
    G --> H[Click Reset Password]
    H --> I{Valid?}
    I -->|No| J[Show Error]
    J --> F
    I -->|Yes| K[Password Updated]
    K --> L[Redirect to Login]
    L --> M[Login with New Password]

    style K fill:#e8f5e9,stroke:#4caf50
```

**Steps:**
1. Click "Forgot Password?" on login page
2. Enter your username
3. Click "Request Password Reset"
4. Check your email for the reset link (valid for 1 hour)
5. Click the link in the email
6. Enter your new password
7. Confirm the new password
8. Click "Reset Password"
9. Login with your new password

---

## 3. Employee Guide

### 3.1 Dashboard Overview

**Route:** `/`

The dashboard provides at-a-glance metrics about your time tracking:

```mermaid
flowchart LR
    subgraph dashboard["Dashboard Components"]
        direction TB
        A[Today's Hours] --> B[Weekly Hours]
        B --> C[Monthly Hours]
        C --> D[Recent Entries]
        D --> E[Project Progress]
        E --> F[Calendar View]
    end

    style dashboard fill:#e3f2fd,stroke:#2196f3
```

**Dashboard Widgets:**

| Widget | Description |
|--------|-------------|
| Today's Summary | Hours worked today with comparison to yesterday |
| Weekly Summary | Total hours this week with comparison to last week |
| Monthly Summary | Total hours this month with comparison to last month |
| Recent Entries | Last 5 timesheet entries |
| Project Progress | Active projects with budget utilization |
| Calendar | Monthly view with color-coded daily hours |

**Calendar Color Coding:**
- **Green**: 8+ hours (complete day)
- **Orange**: 4-7 hours (partial day)
- **Red**: <4 hours (missing time)
- **Gray**: Weekend work

---

### 3.2 Creating Time Entries (Timer)

**Route:** `/timesheets`

```mermaid
flowchart TD
    A[Go to Your Timesheets] --> B[Select Project]
    B --> C[Select Task]
    C --> D[Enter Description - Optional]
    D --> E[Click Start Timer]
    E --> F[Timer Running...]
    F --> G{Ready to Stop?}
    G -->|Stop Now| H[Click Stop Timer]
    G -->|Custom Time| I[Click Select Stop Time]
    G -->|Cancel| J[Click Cancel Timer]

    I --> K[Select End Time]
    K --> L[Click Stop]

    H --> M[Entry Saved]
    L --> M
    J --> N[Entry Discarded]

    M --> O([View in History])

    style F fill:#fff3e0,stroke:#ff9800
    style M fill:#e8f5e9,stroke:#4caf50
    style N fill:#ffebee,stroke:#f44336
```

**Steps:**
1. Navigate to "Your Timesheets"
2. Select a **Project** from the dropdown
3. Select a **Task** from the filtered list
4. Optionally enter a description
5. Click **"Start Timer"**
6. Work on your task...
7. When finished:
   - Click **"Stop Timer"** to save with current time
   - Click **"Select Stop Time"** to choose a specific end time
   - Click **"Cancel Timer"** to discard without saving

**Note:** Timer must run for at least 1 minute to be saved.

---

### 3.3 Creating Time Entries (Manual)

**Route:** `/timesheets`

```mermaid
flowchart TD
    A[Go to Your Timesheets] --> B[Click Add Button]
    B --> C[Dialog Opens]

    subgraph form["Entry Form"]
        C --> D[Select Project]
        D --> E[Select Task]
        E --> F[Enter Description]
        F --> G[Set Start Date/Time]
        G --> H[Set End Date/Time]
    end

    H --> I[Minutes Auto-Calculated]
    I --> J[Click Save]
    J --> K{Valid?}
    K -->|No| L[Show Errors]
    L --> form
    K -->|Yes| M[Entry Saved]
    M --> N([View in History])

    style form fill:#f5f5f5,stroke:#9e9e9e
    style M fill:#e8f5e9,stroke:#4caf50
```

**Steps:**
1. Navigate to "Your Timesheets"
2. Click the **"Add"** button
3. In the dialog:
   - Select a **Project**
   - Select a **Task**
   - Enter a **Description** (optional)
   - Set the **Start Date/Time**
   - Set the **End Date/Time**
4. Review the calculated minutes
5. Click **"Save"**

**Time Adjustment Buttons:** Use the +/- 15 minute buttons for quick adjustments.

---

### 3.4 Managing Your Timesheets

**Route:** `/timesheets`

```mermaid
flowchart TD
    A[View Timesheet History] --> B{Action?}

    B -->|View| C[See Entry Details]
    B -->|Edit| D[Click Edit Icon]
    B -->|Delete| E[Click Delete Icon]

    D --> F[Modify Entry Form]
    F --> G[Click Save]
    G --> H[Entry Updated]

    E --> I[Confirm Delete]
    I -->|Yes| J[Entry Removed]
    I -->|No| A

    subgraph features["Table Features"]
        K[Search]
        L[Sort Columns]
        M[Pagination]
        N[Filter]
    end

    style H fill:#e8f5e9,stroke:#4caf50
    style J fill:#ffebee,stroke:#f44336
```

**Table Columns:**
- Start Time
- End Time
- Project Name
- Task Name
- Hours Worked (H:MM format)
- Billable Status
- Description
- Entry Type (TIMER/MANUAL)

**Actions:**
- **Edit**: Modify any field of an existing entry
- **Delete**: Remove an entry (with confirmation)

---

### 3.5 Viewing Reports

**Route:** `/reports`

```mermaid
flowchart TD
    A[Go to Reports] --> B[View Summary Cards]

    subgraph cards["Summary Cards"]
        B --> C[Billable Hours]
        B --> D[Non-Billable Hours]
        B --> E[Total Hours]
    end

    B --> F{Apply Filters?}
    F -->|Yes| G[Select Date Range]
    G --> H[Select Project]
    F -->|No| I[View Default Data]

    H --> J[Data Updates]
    I --> J

    J --> K[View Calendar]
    J --> L[View Statistics]

    style cards fill:#e3f2fd,stroke:#2196f3
```

**Report Features:**
- **Summary Cards**: Billable, Non-billable, and Total hours
- **Date Range Filter**: Select custom from/to dates
- **Project Filter**: Filter by specific project
- **Calendar View**: Monthly view with daily hours
- **Statistics**: Working days, full days, incomplete days

---

### 3.6 Profile Settings

**Route:** `/profile`

```mermaid
flowchart TD
    A[Go to Profile] --> B{What to Update?}

    B -->|Personal Info| C[Update Fields]
    C --> D[First/Last Name]
    D --> E[Email]
    E --> F[Cellphone]
    F --> G[ID Number]
    G --> H[Click Save]

    B -->|Password| I[Current Password]
    I --> J[New Password]
    J --> K[Confirm Password]
    K --> L[Click Change Password]

    H --> M[Profile Updated]
    L --> N[Password Changed]

    style M fill:#e8f5e9,stroke:#4caf50
    style N fill:#e8f5e9,stroke:#4caf50
```

---

## 4. Manager Guide

Managers have access to all employee features plus administrative capabilities.

### 4.1 Project Management

**Routes:** `/project/list`, `/project/create`, `/project/:id/edit`

```mermaid
flowchart TD
    A[Projects Menu] --> B[View Project List]

    B --> C{Action?}
    C -->|Create| D[Click Create New]
    C -->|Edit| E[Click Edit Icon]
    C -->|Archive| F[Click Archive]
    C -->|View Tasks| G[Click Tasks Icon]

    D --> H[Fill Project Form]
    E --> H

    subgraph form["Project Form"]
        H --> I[Project Name]
        I --> J[Description]
        J --> K[Budgeted Hours]
        K --> L[Budgeted Amount]
        L --> M[Active Status]
    end

    M --> N[Click Save]
    N --> O[Project Saved]

    F --> P[Confirm Archive]
    P --> Q[Project Archived]

    G --> R[Task Management]

    style form fill:#fff3e0,stroke:#ff9800
    style O fill:#e8f5e9,stroke:#4caf50
```

**Project Fields:**
| Field | Description |
|-------|-------------|
| Name | Project identifier (required) |
| Description | Detailed project description |
| Budgeted Hours | Expected total hours |
| Budgeted Amount | Project budget in currency |
| Active | Enable/disable for time tracking |

---

### 4.2 Task Management

**Routes:** `/project/:id/tasks`, `/project/:id/tasks/create`, `/project/:id/tasks/:task_id/edit`

```mermaid
flowchart TD
    A[Open Project] --> B[Click Tasks Tab]
    B --> C[View Task List]

    C --> D{Action?}
    D -->|Create| E[Click Add Task]
    D -->|Edit| F[Click Edit Icon]
    D -->|Delete| G[Click Delete Icon]

    E --> H[Fill Task Form]
    F --> H

    subgraph form["Task Form"]
        H --> I[Task Name]
        I --> J[Description]
        J --> K[Rate Per Hour]
        K --> L[Budgeted Hours]
        L --> M[Is Billable]
        M --> N[Active Status]
    end

    N --> O[Click Save]
    O --> P[Task Saved]

    G --> Q[Confirm Delete]
    Q --> R[Task Removed]

    style form fill:#fff3e0,stroke:#ff9800
    style P fill:#e8f5e9,stroke:#4caf50
```

**Task Fields:**
| Field | Description |
|-------|-------------|
| Name | Task identifier (required) |
| Description | Task details |
| Rate Per Hour | Billing rate for this task |
| Budgeted Hours | Expected hours for task |
| Is Billable | Whether time is billable |
| Active | Enable/disable for selection |

---

### 4.3 Template Management

**Routes:** `/template/list`, `/template/:id/tasks`

```mermaid
flowchart TD
    A[Templates Menu] --> B[View Template List]

    B --> C{Action?}
    C -->|Create| D[Click Create New]
    C -->|Edit| E[Click Edit Icon]
    C -->|Manage Tasks| F[Click Tasks Icon]
    C -->|Delete| G[Click Delete]

    D --> H[Enter Template Name]
    E --> H
    H --> I[Enter Description]
    I --> J[Click Save]
    J --> K[Template Saved]

    F --> L[View Template Tasks]
    L --> M[Add/Remove Tasks]
    M --> N[Tasks Updated]

    style K fill:#e8f5e9,stroke:#4caf50
    style N fill:#e8f5e9,stroke:#4caf50
```

**Use Case:** Create reusable task lists that can be imported when setting up new projects.

---

### 4.4 User Management

**Routes:** `/user/list`, `/user/create`, `/user/:id/edit`

```mermaid
flowchart TD
    A[Users Menu] --> B[View User List]

    B --> C{Action?}
    C -->|Create| D[Click Create User]
    C -->|Edit| E[Click Edit Icon]
    C -->|Manage Roles| F[Click Roles Icon]

    D --> G[Fill User Form]
    E --> G

    subgraph form["User Form"]
        G --> H[Username]
        H --> I[Email]
        I --> J[First/Last Name]
        J --> K[Cellphone]
        K --> L[ID Number]
        L --> M[Password]
        M --> N[Active Status]
    end

    N --> O[Click Save]
    O --> P[User Saved]

    F --> Q[Open Role Dialog]
    Q --> R[Select Roles]
    R --> S[Click Save]
    S --> T[Roles Updated]

    style form fill:#fff3e0,stroke:#ff9800
    style P fill:#e8f5e9,stroke:#4caf50
    style T fill:#e8f5e9,stroke:#4caf50
```

**Role Assignment:**

```mermaid
flowchart LR
    A[Open User Edit] --> B[Click Manage Roles]
    B --> C[Role Dialog Opens]
    C --> D{Select Roles}
    D --> E[MANAGER]
    D --> F[EMPLOYEE]
    E --> G[Click Save]
    F --> G
    G --> H[Roles Applied]

    style H fill:#e8f5e9,stroke:#4caf50
```

---

### 4.5 Team Timesheet Management

**Route:** `/manager/timesheets`

```mermaid
flowchart TD
    A[All Timesheets Menu] --> B[View All Employee Entries]

    B --> C{Filter By?}
    C -->|User| D[Select Employee]
    C -->|Project| E[Select Project]
    C -->|Task| F[Select Task]
    C -->|None| G[View All]

    D --> H[Filtered Results]
    E --> H
    F --> H
    G --> H

    H --> I{Action?}
    I -->|Add for User| J[Click Add Button]
    I -->|Edit Entry| K[Click Edit Icon]
    I -->|Delete Entry| L[Click Delete Icon]
    I -->|Toggle Billable| M[Click Billable Toggle]

    J --> N[Select User]
    N --> O[Fill Entry Form]
    O --> P[Click Save]
    P --> Q[Entry Created]

    K --> R[Modify Entry]
    R --> S[Click Save]
    S --> T[Entry Updated]

    L --> U[Confirm Delete]
    U --> V[Entry Removed]

    M --> W[Billable Status Changed]

    style Q fill:#e8f5e9,stroke:#4caf50
    style T fill:#e8f5e9,stroke:#4caf50
    style V fill:#ffebee,stroke:#f44336
    style W fill:#e8f5e9,stroke:#4caf50
```

**Manager Timesheet Features:**
- View all employee timesheet entries
- Filter by user, project, or task
- Create entries on behalf of employees
- Edit any employee's entries
- Delete entries
- Toggle billable status quickly

---

### 4.6 Reports & Exports

**Route:** `/reports`

```mermaid
flowchart TD
    A[Reports Menu] --> B[View Summary Cards]

    B --> C{Apply Filters}
    C --> D[Select Date Range]
    C --> E[Select User]
    C --> F[Select Project]

    D --> G[Filtered Data]
    E --> G
    F --> G

    G --> H{View Options}
    H --> I[Summary Cards]
    H --> J[Calendar View]
    H --> K[Per-Employee Breakdown]

    G --> L{Export?}
    L -->|Yes| M[Click Export]
    M --> N[Download Excel File]

    style N fill:#e8f5e9,stroke:#4caf50
```

**Export Columns (13):**
1. Start Time
2. End Time
3. Minutes Worked
4. Description
5. Entry Type
6. Is Billable
7. Sell Rate Per Hour
8. Total Amount
9. Employee Name
10. Employee Rate
11. Task Details
12. Task Budget
13. Project Details

---

## 5. Navigation Reference

### Menu Structure by Role

```mermaid
flowchart TD
    subgraph nav["Navigation Menu"]
        direction TB

        subgraph all["All Users"]
            A[Dashboard]
            B[Your Timesheets]
            C[Reports]
            D[Profile]
        end

        subgraph mgr["Manager Only"]
            E[All Timesheets]
            F[Projects]
            G[Templates]
            H[Users]
        end
    end

    style all fill:#e3f2fd,stroke:#2196f3
    style mgr fill:#fff3e0,stroke:#ff9800
```

### Complete Route Map

| Route | Page | Access |
|-------|------|--------|
| `/auth/login` | Login | Public |
| `/auth/register` | Registration | Public |
| `/auth/password-reset-request` | Request Reset | Public |
| `/auth/password-reset/:key` | Reset Password | Public |
| `/auth/access` | Access Denied | Public |
| `/` | Dashboard | Authenticated |
| `/timesheets` | Your Timesheets | Employee+ |
| `/reports` | Reports | Employee+ |
| `/profile` | Profile Settings | Employee+ |
| `/manager/timesheets` | All Timesheets | Manager |
| `/project/list` | Project List | Manager |
| `/project/create` | Create Project | Manager |
| `/project/:id/edit` | Edit Project | Manager |
| `/project/:id/tasks` | Project Tasks | Manager |
| `/project/:id/tasks/create` | Create Task | Manager |
| `/project/:id/tasks/:task_id/edit` | Edit Task | Manager |
| `/template/list` | Template List | Manager |
| `/template/:id/tasks` | Template Tasks | Manager |
| `/user/list` | User List | Manager |
| `/user/create` | Create User | Manager |
| `/user/:id/edit` | Edit User | Manager |

---

## 6. Quick Reference Card

### Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Start Timer | Click "Start Timer" button |
| Stop Timer | Click "Stop Timer" button |
| Quick Time Adjust | +/- 15 min buttons |

### Time Display Format

All time is displayed in **H:MM** format (e.g., "8:30" for 8 hours 30 minutes), not decimals.

### Common Workflows

**Employee Daily Routine:**
1. Login → Redirected to Timesheets
2. Start Timer for current task
3. Stop Timer when done
4. Repeat for each task
5. Check Dashboard for daily summary

**Manager Weekly Review:**
1. Login → Dashboard overview
2. Go to All Timesheets
3. Filter by date range (week)
4. Review team entries
5. Export report for records

### Getting Help

- Contact your system administrator for role changes
- Password issues: Use "Forgot Password" flow
- Technical issues: Contact IT support

---

*Last Updated: December 2025*
