# Early Education Admission System (EEAS)

**Preschool visit requests, enrollment applications and staff review in one PHP portal.**

![PHP](https://img.shields.io/badge/PHP-MySQLi-505989)
![MySQL](https://img.shields.io/badge/MySQL-preschooldb-00618A)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-6932BA)

Families can explore classes, request a visit or apply for a program. Staff review each request, record an outcome with a remark and see the updated counts on the dashboard.

**Academic context** · Industry-guided B.Tech coursework in Artificial Intelligence & Data Science at Sai Spurthi Institute of Technology, JNTU Hyderabad. The team studied, executed and analyzed an externally provided project framework. [Team and acknowledgements](#team-and-acknowledgements)

> **Before running** · The PHP source and interface assets are included. The original academic archive supplies the database separately in `SQL File/preschooldb.sql`. A Git clone excludes this file. [Local setup](#local-setup) explains what a complete demonstration requires.

[Workflow](#admissions-workflow) · [Architecture](#system-architecture) · [Data model](#data-model) · [Requests](#request-reference) · [Setup](#local-setup) · [Evaluation](#evaluation-and-limitations)

## Code tour

Follow one application through the system in three steps.

| Step | Source | What to look for |
| --- | --- | --- |
| 1 · Submit | [Enrollment form](enrollment.php) | PHP generates a nine-digit reference number and inserts a row into `tblenrollment`. |
| 2 · Review | [New applications](admin/new-enrollments.php) → [Decision form](admin/enrollment-details.php) | The queue selects pending rows. Staff open a record by its internal ID and save a decision with a remark. |
| 3 · Count | [Staff dashboard](admin/dashboard.php) | Status queries count the same record under its new outcome. No separate reporting table needs updating. |

## Problem and objectives

A paper register can tell a school who applied, but answering “Which applications still need a decision?” requires checking individual entries. Visit records add another set of dates and outcomes to reconcile.

EEAS gives families a way to submit information remotely and gives staff separate queues for applications and visits. Its three objectives are to publish the current class catalog, collect consistent details at intake and make outstanding work visible by status.

## Admissions workflow

A family can apply directly. A visit is optional and has its own record.

```mermaid
flowchart TD
    F[Family] --> V[Request a visit]
    F --> E[Apply for a program]
    V --> NV[New visitors]
    E --> NE[New enrollments]
    NV --> RV{Staff record attendance and remark}
    NE --> RE{Staff record decision and remark}
    RV --> Y[Visited]
    RV --> N[Not-Visited]
    RE --> A[Accepted]
    RE --> R[Rejected]
```

### Family experience

1. Browse **Home**, **About Us**, **Classes** and **Contact Us**. Class cards show the teacher, age group, timing and capacity.
2. Use **Schedule a Visit** or the home page form to enter guardian contact details, the child's name and age group, a preferred date and time, and a message. A successful submission records a request. It does not reserve an exclusive time slot.
3. Use **Enroll Now** to enter both parents' names, contact details, child information and a message. Choose PlayGroup, Nursery, Junior KG or Senior KG. PHP generates a nine-digit enrollment number and saves the application.
4. On success, the form displays a browser alert and returns to the home page. Families do not need an account. The portal has no parent-facing decision tracker.

### Staff workspace

| Module | What staff can do |
| --- | --- |
| Dashboard | Review teacher, class and sub-admin counts alongside total, new and completed records by outcome. |
| Enrollment review | Open new, accepted, rejected or all applications. Select **View Details** on a new application, choose an outcome and enter an official remark. |
| Visit register | Review all visits or filter by new, visited and missed visits. Record attendance and a remark on a pending request. |
| Record tables | Search and sort lists. The all-enrollments table configures copy, CSV, Excel, PDF, print and column visibility controls. |
| Teacher and class management | Add, edit and delete records, replace pictures and assign a teacher to a class. Maintain subject, schedule, age group and capacity details. |
| Website content | Edit About Us and Contact Us content, including the contact email and phone number. |
| Accounts | Sign in, edit a profile, change or recover a password and sign out. The administrator menu also offers sub-admin creation, username checks, editing, password resets and deletion. |

The sidebar shows sub-admin management for `UserType=1`. New sub-admins receive `UserType=0`. Some management handlers check only for a signed-in session, so menu visibility alone does not establish a reliable permission boundary.

## System architecture

PHP scripts handle form submissions, issue database queries and render HTML in the same request. Public and staff pages use separate configuration includes that point to the same database. The browser loads class and teacher pictures from files whose names are stored in MySQL.

```mermaid
flowchart LR
    P[Family browser] --> W[Public PHP pages]
    S[Staff browser] --> A[Admin PHP pages]
    A <--> H[PHP session]
    W <-->|MySQLi| D[(preschooldb)]
    A <-->|MySQLi| D
    A -->|Upload| I[Class and teacher images]
    I -->|Image requests served| P
```

| Technology | Role in EEAS |
| --- | --- |
| PHP, MySQLi and MySQL | Form processing, staff sessions, relational queries, inserts and updates |
| HTML, CSS, Bootstrap 5 and JavaScript | Public layouts, form controls and submission feedback |
| jQuery, Owl Carousel and WOW.js | Public page interactions, carousel and scroll animations |
| AdminLTE, Bootstrap and DataTables | Staff navigation, searchable tables and export controls |
| Apache and XAMPP | Local server environment described in the academic project |

### Repository map

Selected paths from the repository root.

```text
.
├── index.php                 Home, class and teacher listings, visit intake
├── about.php                 School information
├── classes.php               Class catalog
├── contact.php               School contact details
├── enrollment.php            Program application
├── visit.php                 Dedicated visit request
├── includes/                 Public configuration, header and footer
├── admin/
│   ├── index.php             Staff login
│   ├── dashboard.php         Record counts by status
│   ├── enrollment-details.php
│   ├── visitor-details.php
│   ├── includes/             Staff configuration, navigation and footer
│   ├── classpic/             Class images
│   └── teacherspic/          Teacher images
├── css/                      Public styles
├── js/                       Public interactions
├── scss/                     Stylesheet sources
├── img/                      Site imagery
├── lib/                      Browser libraries
├── dist/                     Dashboard assets
└── plugins/                  Bundled plugins
```

## Data model

The original SQL export defines six InnoDB tables, each with an auto-incrementing integer primary key. The column names below preserve the spelling used by PHP and the export.

```mermaid
erDiagram
    tblteachers o|..o{ tblclasses : teaches
    tblteachers {
        int id PK
        varchar fullName
    }
    tblclasses {
        int id PK
        int teacherId
        varchar className
    }
```

The diagram shows a logical association. A class can have a null teacher ID, and the export declares no foreign key. Public listings use an inner join, so a class without a matching teacher disappears from those listings.

Both request tables default to a null status, set `postingDate` on insertion and update `updationDate` when a row changes. The visit time is stored as text. The enrollment number is a separate `BIGINT` without a unique index.

| Table | Important fields and behavior |
| --- | --- |
| `tblteachers` | `id`, `fullName`, `teacherSubject`, contact fields and `teacherPic` supply the teacher directory. |
| `tblclasses` | `teacherId` joins to `tblteachers.id`. Each class stores `className`, `ageGroup`, `classTiming`, `capacity` and `feacturePic`. |
| `tblenrollment` | Stores family details, `enrollmentNumber`, `enrollProgram`, `message`, `enrollStatus` and `officialRemark`. Staff open records by internal `id`. |
| `tblvisitor` | Stores `gurdianName`, `gurdianEmail`, child details, `visitTime`, `message`, `status` and `officeRemark`. |
| `tbladmin` | Staff identity, login, password representation, profile details and `UserType`. |
| `tblpage` | `PageType` selects the `aboutus` or `contactus` entry. Staff update its title, description and applicable contact fields. |

**How the queues work.** The dashboard and list pages treat a null or empty status as new. Updating a record changes which query matches it. The detail page then shows the saved outcome and remark in place of the decision form.

**Why acceptance does not allocate a seat.** The class catalog uses a teacher–class join. The enrollment form stores a fixed program label independently of the catalog. Accepting an application updates its status and remark without decrementing class capacity or linking a visit.

## Request reference

These are browser form handlers. Responses use HTML, redirects or JavaScript. The field names below match the PHP handlers, including spelling variations.

| Method and path | Inputs | Result |
| --- | --- | --- |
| POST `index.php` or `visit.php` | `gname`, `emailid`, `cname`, `agegroup`, `visittime`, `message`, `submit` | Insert visit and return browser feedback. |
| POST `enrollment.php` | `fathername`, `mothername`, `parentmobno`, `parentemail`, `cname`, `agegroup`, `erollprogram`, `message`, `submit` | Insert application and return browser feedback. |
| POST `admin/index.php` | `username`, `inputpwd`, `login` | Set staff session and redirect to dashboard on success. |
| POST `admin/check_availability.php` | `username` | Return an HTML availability message and script controlling the submit button. |
| GET or POST `admin/enrollment-details.php?enrollid=ID` | Record ID in query string. POST adds `status`, `officialremak`, `submit`. | Display application or save Accepted / Rejected. |
| GET or POST `admin/visitor-details.php?vid=ID` | Record ID in query string. POST adds `status`, `officialremak`, `submit`. | Display visit or save Visited / Not-Visited. |

## Local setup

Use an isolated local server and fictitious records only. The application handles information about children and families.

1. Install Git and a PHP-capable web server with MySQLi, PHP sessions, file uploads and a MySQL-compatible database. XAMPP is the original local environment. No exact runtime version is specified.
2. In the Apache document root (`htdocs` in a standard XAMPP installation), run

   ```bash
   git clone https://github.com/raghu-3113/Early-Education-Admission-System.git
   cd Early-Education-Admission-System
   ```

3. Start the database service. Create an empty database named `preschooldb`. In phpMyAdmin, select that database, choose **Import** and load a sanitized copy of `SQL File/preschooldb.sql` from the original archive. The export includes account and family records. Keep it private and use synthetic replacements for demonstrations. Verify the six tables above, both page entries and a test staff account. **A fresh clone alone cannot complete this step.**
4. Check the local connection settings against `includes/config.php` and `admin/includes/config.php`. The login page uses the public configuration. Both files specify the connection directly. There is no environment-file loader or dependency installation step for the bundled application. Keep local credentials private.
5. Allow the PHP process to write to `admin/classpic/` and `admin/teacherspic/` for picture uploads. Start Apache. Public pages load some scripts and styles from external CDNs.
6. With Apache on port 80 and the default clone folder, open the public site at `http://localhost/Early-Education-Admission-System/` and staff login at `http://localhost/Early-Education-Admission-System/admin/`. Adjust the port if your server uses another one.

## Evaluation and limitations

Source inspection establishes the following expected behavior. These checks require a restored database for runtime verification.

| Demonstration | Expected observation |
| --- | --- |
| Add a teacher, then assign that teacher to a new class | The public catalog shows the class with the assigned teacher. |
| Submit a test application, then accept it with a remark | The application moves from new to accepted on refresh. The total stays the same after review. |
| Request a visit through the dedicated form and mark it missed | The record appears in the Not Visited list with its remark. |

The project demonstrates relational joins, session handling and the use of status fields to coordinate staff work. A preschool office could use these workflows to explore digital intake and attendance tracking. Staff make the decisions manually. The repository provides no trained model, evaluation dataset or measured performance results.

### Known constraints

- The Classes page displays a visit form without a corresponding insert handler. Use the home page or dedicated visit page.
- The youngest age option displays 18 months to 2 years but submits 18 months to 3 years.
- The application generates enrollment numbers randomly without an explicit collision check in the submission handler.
- Direct SQL interpolation, MD5 password hashing, inconsistent role enforcement and limited upload validation make public deployment unsafe.

### Proposed improvements

1. Supply a versioned database schema, synthetic fixtures and repeatable workflow tests.
2. Adopt parameterized queries, modern password hashing, server-side authorization, CSRF protection and stronger upload checks.
3. Consolidate visit handling and age options. Validate visit availability and enforce unique enrollment references.
4. Link applications to class offerings and handle seat assignment transactionally. Add an authenticated family status view with appropriate privacy controls.

## Team and acknowledgements

**Project team** · CH. Vamsi Krishna · G. Sasi Kumar · P. Jeevan · N. Raghu Babu · U. Poojitha

The team acknowledges the external framework and guidance provided for this industry-guided academic project. The repository is shared for academic learning and demonstration. The coursework focused on understanding, executing and analyzing the supplied system.

## License

No project-wide license is included. Bundled third-party components retain their own license notices.
