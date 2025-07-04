# User Roles and Access Rights in Odoo Construction

This document outlines the access rights and permissions defined for various user roles in the custom Odoo Construction module.

> Reference: [Odoo 18.0 Access Rights Documentation](https://www.odoo.com/documentation/18.0/applications/general/users/access_rights.html)

---

## 🧑‍💼 1. Project Manager

**Role Summary**: Oversees entire construction projects, responsible for planning, budgeting, and assigning tasks.

**Access Rights**:
- ✅ Full access to **Projects**, **BoQs**, and **Tasks**
- ✅ Can view and approve **Material Requests**
- ✅ Can assign **Site Managers** and monitor progress
- ✅ Read and write access to **Documents**, **Employees**, and **Vendors**
- ❌ No access to Admin settings or Accounting

---

## 👷 2. Site Manager

**Role Summary**: Manages day-to-day operations on the construction site.

**Access Rights**:
- ✅ Access to **Project Tasks** assigned to their site
- ✅ Can view and update **Material Requests** for their site
- ✅ Can check-in labor attendance and progress
- ❌ Cannot modify project budgets
- ❌ No access to HR, Finance, or high-level reporting

---

## 🛒 3. Vendor

**Role Summary**: External vendor responsible for supplying materials or subcontracting work.

**Access Rights**:
- ✅ Limited access to **Purchase Orders** and **Requests for Quotation (RFQ)** assigned to them
- ✅ Can upload **Invoices** and **Delivery Notes**
- ❌ No access to internal operations or other vendor data

---

## 🧑‍💼 4. Customer

**Role Summary**: The end client who owns the project.

**Access Rights**:
- ✅ Read-only access to their own **Projects**, **Progress Reports**, and **Invoices**
- ✅ Can receive automated updates and milestone approvals
- ❌ No write or administrative access

---

## 🔐 Technical Notes

- Custom groups defined under XML:  
  `res.groups` with names like:
  - `construction.group_project_manager`
  - `construction.group_site_manager`
  - `construction.group_vendor`
  - `construction.group_customer`

- Access rights controlled via:
  - `ir.model.access.csv`
  - Record rules (`ir.rule`) scoped by user groups
  - Menus hidden using `groups="..."` attribute

---

## 🧪 Testing Checklist

| Role           | Can Create Project | Can View Tasks | Can Place Purchase | Can Approve BoQ | Can Edit Attendance |
|----------------|-------------------|----------------|--------------------|------------------|---------------------|
| Project Manager | ✅                | ✅             | ✅                 | ✅               | ❌                  |
| Site Manager    | ❌                | ✅             | ❌                 | ❌               | ✅                  |
| Vendor          | ❌                | ❌             | ✅ (Assigned)      | ❌               | ❌                  |
| Customer        | ❌                | ✅ (Read-only) | ❌                 | ❌               | ❌                  |

---

## 🧠 How to Configure These Roles in Odoo (Without Code)

You can configure these roles entirely via the Odoo UI — no Python needed.

---
### 🧩 Step 1: Create User Groups

1. **Settings** → **Users & Companies** → **Groups**
2. Click **Create**
3. Fill in the details:
   - **Group Name**: `Construction / Project Manager`
   - **Category**: Extra (or your custom category)
   - **Users**: Assign any users who should be Project Managers
   - **Inherited Groups**: Add the following to inherit permissions and menus:

#### 🔗 Inherited Groups:

| App / Feature      | Inherited Group                      |
|--------------------|--------------------------------------|
| Project            | Project / Administrator              |
| Timesheets         | Timesheets / User: All Timesheets    |
| Documents          | Documents / User                     |
| Field Service      | Field Service / User                 |
| Planning           | Planning / User                      |
| Miscellaneous      | Default Access for New Users         |
| Project Mgmt Tools | Use Milestones                       |
| Task Tools         | Use Task Dependencies                |
| Time Billing       | Use Time Billing                     |

---

#### 📂 Menus Automatically Gained Through Inheritance:

| Module         | Menu Path                                      |
|----------------|------------------------------------------------|
| Documents      | Documents / Documents                          |
| Project        | Project / Projects                             |
| Project        | Project / Configuration / Projects             |
| Timesheets     | Timesheets / Timesheets                        |
| Project        | Project / Configuration / Project Stages       |
| Timesheets     | Timesheets / Timesheets / All Timesheets       |
| Planning       | Planning / Reporting / Planning Analysis       |
| Timesheets     | Timesheets / To Validate / All Timesheets      |
| Planning       | Planning / Reporting / Planning / Timesheets Analysis |
| Field Service  | Field Service / Planning                       |
| Planning       | Planning / My Planning                         |
| Apps           | Documents, Project, Timesheets, Planning       |

> ✅ Thanks to these inherited groups, the user automatically gains access to related menus and models without extra configuration.

---

You can continue customizing the group's **access control** and **record rules** as needed.


## 📌 Summary

Role-based access control ensures users can only see or modify data they are responsible for, reducing human error and maintaining system security. This access matrix follows the best practices outlined in Odoo’s official access rights documentation.

