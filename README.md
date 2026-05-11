HeveaBoard OneView™ | Industrial Traceability & BI Platform

OneView™ is an enterprise-grade ERP and Business Intelligence (BI) solution engineered to unify fragmented data silos across 6 industrial production sections. 

The platform provides a single source of truth for manufacturing lifecycles, transitioning the organization from manual spreadsheet tracking to automated, real-time data governance.

( ! IMPORTANT )

Proprietary Notice: 

This repository is a technical case study. 

The source code is the intellectual property of the employer and is not publicly available. 

This documentation serves as a professional showcase of system architecture, security logic, and business impact.

🏗️ System Architecture

19-Tier Role-Based Access Control (RBAC)

The system manages a granular hierarchy of 19 roles to secure proprietary industrial data across all organizational levels.

Super Admin (IT):

* Table Structure Manager: Full UI-driven control to Add, Edit, Delete, and Reorder database columns and modify data types.

* Database Manager: Direct CRUD access to raw records with permanent deletion safeguards and warning banners.

* User Management: Centralized control for account creation, password resets, and user deactivation.

Admin (Deputy General Manager (DGM) – Plant Operation):

* Global visibility into all production records.

* Full access to the CSV Hub, Report Module, and Trace™ Engine for high-level oversight.

Managers (Press, Sanding, Packing, Loading, SCP, Lab, Other 1, Other 2):

* Departmental oversight with access to the Report Module (Bar Charts) and the Trace™ Engine for operational auditing.

Staff (Press, Sanding, Packing, Loading, SCP, Lab, Other 1, Other 2):

* High-velocity data entry via the CSV Import Engine with built-in duplicate detection logic.

Viewer:

* Restricted read-only access designed for stakeholders.

* Capability to enter a Board ID in the Trace™ module to monitor process status without editing privileges.

🔍 The Trace™ Engine (Traceability Engineering)

The platform's core innovation maps a single Board ID through a fixed linear sequence to monitor production health and audit history.

Verified Trace Flow Order:

Press ➔ Sanding ➔ Packing ➔ Loading ➔ SCP ➔ Lab

* Sequential Logic: Executes a search across decoupled departmental tables in the exact order of physical production.

* Outcome: Pinpoints exactly where a board is stalled in the lifecycle or identifies missing data stages instantly.

🛠️ Industrial ETL & Data Integrity

* CSV Processing Engine: Processes large industrial datasets with strict CSV UTF-8 (Comma delimited) validation.

* Duplicate Detection Logic: Custom logic identifies and skips duplicate records during import, ensuring data accuracy and providing real-time feedback on "Skipped Rows."

* Schema Control: A "Protected Column" system prevents the accidental deletion of critical architectural fields during schema updates.

* UI/UX for Data: Optimized tables featuring horizontal scrolling, real-time search filtering, and column-header sorting for large manufacturing datasets.

💻 Technical Skillset Demonstrated

* Frontend Architecture: Developed a high-contrast dashboard optimized for Google Chrome and Microsoft Edge.

* Backend Logic: Engineered middleware for 19-tier permission verification and secure session management.

* Database Design: Designed a relational architecture across 10+ core production tables with optimized indexing for rapid Board ID searches.

* BI Visualization: Built a dynamic module generating Bar Charts based on user-selected Metrics (e.g., Total Pieces) and Date Groupings (e.g., Group by Date).

📈 Professional Impact

* Audit Efficiency: Optimized "Product Trace" workflows from manual search to under 2 seconds.

* Data Integrity: Eliminated schema-mismatch and duplicate data errors via a GUI-based Table Structure Manager and strict ETL validation.

* Centralization: Unified 6 production sections into a single dashboard, replacing fragmented legacy tracking methods.

* Operational Security: Secured proprietary industrial data using a strictly enforced departmental permission matrix.

📧 Contact

* LinkedIn: https://www.linkedin.com/in/saymaharanmohan
