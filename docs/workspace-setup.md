# Workspace accounts

Use this page if the newsletter inbox belongs to a Google Workspace organization. If it is a personal Gmail account, skip this page.

## What your Workspace admin must enable

Every Workspace edition gets AI Studio by default. The admin can limit it by organizational unit or group ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace)). If a user sees "You do not have access to Google AI Studio," the admin has most likely turned it off for that user ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#troubleshooting)).

An admin in the [Admin console](https://admin.google.com/) needs to check these settings for your organizational unit or group. Each path comes from Google's admin checklist ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).

1. **Apps > Additional Google services > AI Studio**: set Service status to **ON**. Turning AI Studio off also blocks Gemini API billing for those users ([Turn AI Studio on or off](https://knowledge.workspace.google.com/admin/users/access/turn-google-ai-studio-on-or-off-for-users)).
2. **Apps > Additional Google services > Google Cloud Platform**: set Service status to **ON**. AI Studio alone does not let users create projects or keys ([Control who uses Google Cloud](https://support.google.com/a/answer/9197205)).
3. **Cloud Resource Manager API settings > Project Creation Settings**: turn on **Allow users to create projects** ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).
4. If the domain removed the default **Project Creator** role, either grant that role to the user or create a project for them and have them import it into AI Studio ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).
5. Check that no organization policy blocks `generativelanguage.googleapis.com` ([restricting services](https://docs.cloud.google.com/organization-policy/restrict-services)).

A Workspace for Education account must belong to a user 18 or older ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).

An admin who wants only billing managers to have AI Studio can create a group, turn on its **Security** label, and set AI Studio to ON for that group only ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#billing-group)).

Domains start with the **Billing Account Creator** role for all users at the organization level ([Resource Manager docs](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization)). The admin changes this only if the domain has removed it.

## Billing on a Workspace account

The billing docs do not say whether a Workspace admin can see or block a billing account that you create. Ask your admin before you add a payment method with your work login.

For the paid tier, open [AI Studio Projects](https://aistudio.google.com/projects) and follow the billing steps in the [billing guide](https://ai.google.dev/gemini-api/docs/billing#setup-billing).
