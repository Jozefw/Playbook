Support Engineering Playbook
Version: 1.0
Maintained by:  Support Engineers
Last Updated: August 29, 2025
Audience: Internal Support Teams (Tier 1, Tier 2, Engineering Liaisons, PMs, OPs)
Confidentiality: 🚫 Internal Use Only – Do not distribute externally
📂 Table of Contents
Overview & Purpose
Scope of Support
Device Setup & Configuration
Support Model, SLAs & Operational Coverage
Communication & Ticketing Protocols
Issue Resolution Procedures
Support Response Workflow
Resolution Workflow
Device Replacement Workflow
Engineering Escalation Protocol
App Reference Materials
Ancillary Processes
1. 📘 Overview & Purpose
The purpose of this playbook is to provide a standardized and comprehensive reference for Amazon support staff handling technical issues related to the Amazon Signage Stick and associated platforms. It defines best practices, escalation paths, customer communication protocols, and step-by-step issue resolution processes.
This document should be the single source of truth for support interactions involving Amazon Signage devices and is updated in alignment with product changes, engineering feedback, and customer experience improvements.
2. 🎯 Scope of Support
2.1 ✅ Supported Products & Services
The following products are directly supported by the Amazon Signage team:
Amazon Signage Stick (including both hardware and firmware/software)
Signage Manager Portal
URL: 

Supported CMS (Content Management System) Integrations
Examples: BrightSign, ScreenCloud, etc. (refer to CMS compatibility matrix)
2.2 ❌ Out-of-Scope Items
The support team is not responsible for the following:
Amazon retail account authentication or management
External or customer-owned network infrastructure issues (e.g., routers, ISPs)
Third-party application issues (unless validated CMS integration)
DOA (Dead on Arrival) hardware replacements – refer to hardware RMA process
3. ⚙️ Device Setup & Configuration
3.1 Setup Methods – Overview
Amazon Signage devices can be configured using two supported methods:
 
Method
Tools Required
Ideal Use Case
Remote Control
Included Amazon remote
Small deployments or single units
Mobile App
iOS/Android device
Large-scale deployments, faster setup, remote monitoring
3.2 Remote Control Setup Process
Steps:
Connect device to display and power using the provided adapter (not TV USB).
Use remote control to navigate to Settings > Network & Internet to configure Wi-Fi.
Follow on-screen pairing instructions to connect to Signage Manager.
If device fails to boot or is stuck on splash screen ("smile logo"), see Section 6.1.
3.3 Mobile App Setup Process
Steps:
Download the Amazon Signage App from the App Store or Google Play.
Enable Bluetooth and Location Services on the mobile device.
Open app, scan for available Signage devices.
Select device, initiate pairing, and complete CMS configuration.
Optionally enroll device into Signage Manager for remote management.
Note: Ensure phone and signage device are on the same Wi-Fi network.
3.4 Critical Information to Gather Before Troubleshooting
Collect the following before initiating any troubleshooting:
Device Serial Number (DSN):
Settings > About > Serial Number
Firmware Build Number:
Settings > About > Build Number
CMS Platform in Use:
Confirm which CMS is currently configured
Content Type Affected:
Static image, video, playlist, etc.
Setup Method Used:
Mobile app or remote control
4. 🧱 Support Model, SLAs & Operational Coverage
4.1 Severity Definitions & SLAs
Support response times are governed by severity level and customer impact. Escalations to Engineering follow the same SLA matrix.
 
Severity
SIM Level
Days Of Direct Engagement
Recurring Single Issue
Impact Description
Support Response
Engineering Response
Blocker (1)
Sev-1
Over 1 week
8 issues
25–100% of users impacted, no workaround
2 hours
2 hours
Critical (2)
Sev-2
5 days
5 issues
~25% of users affected, no workaround
4 hours
4 hours
Major (3)
Sev-3
3-5 Days
3 issues
5–25% impacted, workaround exists
1 business day
1 business day
Minor (4)
Sev-4
2-3 days
2 issues
General inquiries or <5% affected
2 business days
2 business days
SLA compliance is monitored weekly. Please log all interactions accurately in Jira.
4.2 Support Availability
Standard Support Hours:
Monday to Friday, 9:00 AM – 5:00 PM PST
Emergency Support:
Available off-hours for Sev-1 and Sev-2 escalations only
5. 📬 Communication & Ticketing Protocols
5.1 Communication Channels
📧 Direct Email Support
Inbox: signage-support@amazon.com
Every inbound request must be linked to a Jira ticket
Use the Mailbox Access Guide to gain access
Shared mailbox permissions are controlled by the signage-support-sharedmb group
🎫 SIM (Support Incident Management) Tickets
Origin: Amazon Customer Service (CS)
Signage Support owns once assigned
Jira ticket needed only if escalated to Engineering
5.2 Customer Communication Guidelines
🕐 Initial Response Protocol (All Tickets)
Acknowledge the inquiry within SLA
Request missing device details (if not provided)
Confirm setup method (Remote/Mobile)
Set expectations and next steps
Assign internal ownership (if needed)
📧 Email Best Practices
Use signage-support@amazon.com as sender
Maintain professional, empathetic, and non-technical tone
Use clear structure:
Issue summary
Troubleshooting steps attempted
Resolution or next action
Always log communication in Jira
📞 Phone Etiquette (Sev-1/2 Only)
Use Amazon UC voice solution
Document conversation notes in ticket
Follow up with written confirmation email
6. 🔧 Issue Resolution Procedures
6.1 Signage Stick Does Not Boot Up (Stuck on Smile Logo)
Possible Causes:
Low power supply (using TV USB instead of power adapter)
Flash memory corruption
Resolution:
Use provided wall adapter
If persists → initiate replacement (see Section 7)
6.2 Remote Control Not Pairing/Responding
Steps:
Hold Home button for 10 seconds → watch for “Press to start”
Stay within 10 feet of device
Replace batteries
Reset remote: Hold Left + Menu + Back for 12s, then press Home
Power cycle device
6.3 Mobile App Issues
Symptom
Resolution
App won’t install
Ensure OS meets minimum: iOS 13+, Android 9–15
Bluetooth fails
Enable Bluetooth + Location Services + App Permissions
App can't find device
Ensure on same Wi-Fi network, restart app/device
Content not syncing
Check CMS integration, refresh playlist, verify file formats and sizes
6.4 Network Configuration Problems
Wi-Fi Not Connecting (Either Method):
Navigate to: Settings > Network & Internet
Refresh network list
Restart:
Device (unplug, wait 1 min, replug)
Modem/router (full power cycle)
Try Ethernet via supported adapter
6.5 CMS Management
Changing CMS Provider:
Remote Control:
a.                  Remove device from Signage Manager
b.                  Factory reset
c.                   Re-enroll using new CMS credentials
Mobile App:
a.                  Open device settings > Reset
b.                  Scan for DSN
c.                   Configure new CMS
6.6 Factory Reset
Remote:
Hold Back + Right arrow for 10 seconds → Confirm on screen
Mobile App:
Settings > Factory Reset > Confirm > Follow recovery steps
6.7 Content Display Errors
If CMS preview shows issue → CMS problem
If CMS looks fine:
Optimize image file size and format (prefer JPEG)
Reduce resolution or compress files
7. 📦 Support Response Workflow
7.1 📞 Customer Email
Level of Complexity/Time Discernment:
a.                  Severity
b.                  Complexity
c.                   Urgency

7.2 Contact - Preliminary Questions / House Cleaning tasks
a.                  Example
i.power source
ii.battery check
iii.HDMI
7.3 Continued Exploration
a.                  Non-productive exploration
i.customer can’t assist in guiding to a resolution after a few clarifying turns
ii.customer's answers start to drift
iii.customer non responsive / Ignores request
Offer Solutions from FAQ Docs/KB
b.                  Productive Exploration
i.Customers response reveals a direction towards resolution/ pattern
New Issue
Recurring Issue
ii.Customer Non-Responsive
7.4 Follow-up every 2 days

7.5 Dead Time: 7 -10 day of no response - Close ticket

8. 📦
8.1 Customer Self Resolution
8.2 Support Engineer Resolution

8.3 Support Engineer Escalation to Engineer for resolution

8.4 Close Ticket

8.5 Update KB/Docs
9. 📦 Device Replacement Workflow
When a Signage Stick requires flashing and cannot be supported remotely:
Collect Recipient Details:
Full Name, Phone, Shipping Address
Submit Request:
Use [Amazon Mail Services Form] – Cost Center: 2554
Send Prepaid Return Envelope
Confirm Delivery and OOBE Success
Upon Return:
Attempt to reproduce issue before flashing
If issue confirmed:
Check if it’s logged in Jira
If new → escalate to Engineering (create TET Jira)
Post-analysis:
Flash if resolved
Prepare for reuse
Ship to Engineering if needed
10. 🚨 Engineering Escalation Protocol
10.1 Pre-Escalation Checklist
✔️ Troubleshooting completed
✔️ All required data collected
✔️ Steps to reproduce documented
✔️ CMS-specific issues ruled out
✔️ Known issue list reviewed
10.2 Jira Ticket Requirements
Include:
Severity Level
Device Info:
DSN, Build Number, OS Version
Issue Summary:
Clear title, expected vs. actual behavior
Repro Steps
Customer Impact:
Devices affected, business disruption
Logs/Screenshots
Troubleshooting steps already taken
9. 📎 Appendix & Reference Materials
Creating a Jira Ticket: Step-by-Step Guide
Amazon UC Setup Instructions
SIM Access Portal
Shared Mailbox Access
Ancillary Processes
Lenok Star Review Process
Purpose:
To establish a ongoing process for managing star ratings reviews for any ADS external product offerings on Amazon.com
Scope:
For current scope focus on Lenok product only.
Slack Channel Setup:
Set up a Slack channel (Star Process)
star-oversight
Product 
Marketing 
GTM 
Support 
Ops 
Engineering: 
Star Review Workflow
Review Trigger
Email triggered when any comment added to Amazon Page, Apps Store
Example email:
Re- Amazon Product Review Update - 2025-08-07.eml
Rating Scenarios
4+ stars:
PM preview for Marketing/PR usage
< 4 stars :
PM investigate Issue
Unverified
Take down the review
Reach Lingxi Lingxi Shang
Verified
Check if it's a known Support issue (24 hours SLA)
If known-
Reference existing Jira ticket
Update ticket status
If new Issue-
Send notification to Slack channel for team visibility
Submit slack channel template
image001.png
1 star:
Follow same process (Slack).
 
Additionally, communicate to L7/Yanning level on current status (e.g work in progress) within same day of notification
Issue Resolution Process
Support creates Jira ticket
Ticket Disposition Options:
Resolvable by Support
Update and close ticket
Requires Engineering Investigation
Escalate to engineering team
Clone Ticket to Teton
Add support engineering as watcher
Note steps investigated towards root cause
Note escalation to engineering in ASCS ticket and close
Once resolved:
Engineering and Support
Update Knowledge Base (KB) / FAQ - PM or Support?

Process Flow
image002.png
🔄 Document Maintenance
This playbook is reviewed and updated quarterly or upon major product updates. Suggestions for improvement should be submitted to the Signage Support Engineering team.# Playbook
