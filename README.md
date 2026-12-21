# CheckGate — Smart Issue Checklists & DoD for Jira

**CheckGate** is a powerful, 100% native Atlassian Forge app designed to help software engineering, product, and QA teams enforce a strict **Definition of Done (DoD)** directly inside Jira issues. 

CheckGate ensures zero external data egress—all your checklist data stays securely within your Jira site using encrypted issue properties.

---

## 🚀 Key Features
- **Issue Panel Checklist:** Add, check, uncheck, and manage custom checklist items right inside the Jira issue view.
- **Required Gatekeeper Validator:** Block issues from moving to "Done" or "Resolved" states if mandatory items are left unchecked.
- **Project-Level Templates:** Automatically load default or bug-specific checklists for newly created issues based on issue types.
- **Bulk Paste:** Paste multiple checklist items at once to speed up grooming and planning.

---

## 📥 Installation

1. Navigate to the **Atlassian Marketplace**.
2. Search for **CheckGate: Smart Issue Checklists & DoD**.
3. Click **Try it free** or **Get app** and select your Jira instance.
4. Once installed, CheckGate's Definition of Done panel will automatically appear on all Jira issues.

---

## 📖 User Guide / How to Use

### 1. Managing Checklists in the Issue Panel
- Open any Jira issue.
- Look for the **CheckGate — Definition of Done** panel on the issue layout.
- Click **Add Item** to type a new checklist item.
- **Marking as Required:** Prefix any item text with an asterisk (`*`) or toggle the "Required" checkbox. Required items must be checked before a workflow transition is permitted.
- Click the checkbox to mark items as complete. CheckGate automatically logs who completed the item and when.

### 2. Setting up the Workflow Gatekeeper (Blocker)
To prevent users from closing an issue with pending required checklist items:
1. Go to your Jira Project Settings → **Workflows**.
2. Edit your active workflow and click on the transition leading to **Done** or **Resolved** (e.g., *Done* or *Close*).
3. Click on **Validators** → **Add Validator**.
4. Choose **CheckGate Required Items Gatekeeper** from the list and add it.
5. Publish your workflow. Now, Jira will block any transition if required checklist items are pending!

### 3. Configuring Project Templates & Auto-Apply
- Go to your Jira Project Settings → **CheckGate Templates** (Global Page).
- Enable the toggle for **"Auto-apply checklists when new issues are created"**.
- Customize your templates for **Bug**, **Task**, or **Default** issues (one item per line. Prefix with `*` for required items).
- Click **Save Templates**. Future issues created in this project will automatically inherit these checklist items.

---

## 🔒 Security & Privacy
CheckGate runs entirely on **Atlassian Forge**. No external servers or databases are used, and no user data ever leaves your Atlassian ecosystem.

## 🤝 Support & Issues
Need help or want to request a feature? Visit our [Support & Issue Tracker](https://github.com/gurukulai-lab/checkgate-docs/issues).
