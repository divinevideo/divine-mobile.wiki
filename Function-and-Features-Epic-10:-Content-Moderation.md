**Content Moderation** is a critical launch requirement focused on maintaining community standards through automated detection, user-initiated reporting, and a centralized admin management system.

Status: 🟢 Live / 🟡 In Progress / 🔴 Blocked
Links: [Figma File 🔗] | [[Github Epic](https://github.com/divinevideo/divine-mobile/issues/604)]

| User Flow | User Story | Github ticket|
| :--- | :---: | ---: |
| User-Initiated Reporting Flow - Reporting Content| As a user, I want to report a video that violates community standards so that it can be reviewed and the platform remains safe. | [584](https://github.com/orgs/divinevideo/projects/2/views/10?pane=issue&itemId=3716973773&issue=divinevideo%7Cdivine-mobile%7C584) |
| User-Initiated Reporting Flow - Report Reasons | As a user, I want to select from a list of predefined reasons (compliant with Apple and Google store policies) when reporting a video so that my report is properly categorized for moderators. | [499](https://github.com/orgs/divinevideo/projects/2/views/10?pane=issue&itemId=3716973773&issue=divinevideo%7Cdivine-mobile%7C499)|
| User-Initiated Reporting Flow - Reporting Confirmation| As a user, I want to receive a confirmation message after submitting a report so that I know my action was successful. | TBC |
| User-Initiated Reporting Flow - Safety Actions | As a user, I want the option to report content directly from the video interface or share menu to minimize friction in maintaining safety. | TBC|

_# 1. User-Initiated Reporting Flow_
_This flow covers how a standard user identifies and reports content that violates community standards._

_User Stories:_


_Reporting Content (#584): As a user, I want to report a video that violates community standards so that it can be reviewed and the platform remains safe._


_Report Reasons (#499): As a user, I want to select from a list of predefined reasons (compliant with Apple and Google store policies) when reporting a video so that my report is properly categorized for moderators._


_Report Confirmation: As a user, I want to receive a confirmation message after submitting a report so that I know my action was successful._


_In-App Safety Actions: As a user, I want the option to report content directly from the video interface or share menu to minimize friction in maintaining safety._

# 2. User Safety & Relationship Management Flow
This flow allows users to control their own experience by hiding content or users they find objectionable.

User Stories:


Mute/Block User (#585, #501, #503): As a user, I want to mute or block another user so that I no longer see their content or comments in my feed.


Unmute/Unblock User (#502, #504): As a user, I want to manage my list of muted and blocked users in settings so that I can restore access to their content if I change my mind.


Content Filtering: As a user, I want reported or blocked content to be immediately hidden or blurred in my view to comply with app store safety requirements.

# 3. Automated Content Analysis (Guardrail) Flow
This backend-driven flow occurs automatically upon video upload to detect harmful content before it reaches the broader community.

User Stories:


Automatic Scanning on Upload: As the platform, I want to automatically scan every uploaded video using automated services (e.g., Sightengine, Hive AI) to detect NSFW, violence, or deepfake content.


Frame Analysis: As the system, I want to extract and analyze multiple frames from each 6.3-second video to ensure thorough detection of prohibited visual elements.


AI Detection: As the system, I want to flag content detected as AI-generated or deepfake so that users are informed of its origin via in-app badging.


Quarantine Enforcement: As the system, I want to automatically quarantine content that exceeds safety thresholds (e.g., HTTP 451) so that it is inaccessible until a human moderator approves it.

# 4. Administrative Moderation & Dashboard Flow
This flow enables the diVine trust and safety team to manage reports and enforce platform-wide bans.

User Stories:


Admin Dashboard Access (#10.7): As a moderator, I want to access a secure dashboard (via Cloudflare Access) so that I can manage the moderation queue and review statistics.


Human Review Workflow: As a moderator, I want to view a queue of reported and automatically flagged content so that I can make final determinations on content status.


Communication with Users: As a moderator, I want to use Direct Messages (NIP-17) to communicate with users who have been reported or whose content has been quarantined for clarification.


Threshold Configuration: As an admin, I want to configure the sensitivity thresholds for automated detection (SAFE/REVIEW/QUARANTINE) to adapt to changing community standards.

# 5. Moderation Persistence & Enforcement Flow
This technical flow ensures that moderation actions are consistent and difficult to bypass.

User Stories:


Centralized Moderation Database (#10.8): As a developer, I want to maintain an authoritative database of all moderation decisions separate from relay storage so that bans are persistent across infrastructure changes.


Relay-Level Enforcement: As a developer, I want the relay to query the centralized database to enforce bans on content and event publishing across all instances.


ProofMode Integration: As a moderator, I want the system to verify ProofMode signatures to automatically trust content from verified sources and skip unnecessary AI analysis.

# Roadmap & Future User Stories

_Creator Appeal Process: As a creator, I want a formal process to appeal content bans or account restrictions so that I can resolve disputes with moderators._


_Automated Rules (Osprey Integration): As a moderator, I want to set up automated rule patterns (e.g., Discord's Osprey) that trigger actions based on user history or patterns._


_Transparency Reporting: As a user, I want access to transparency reports regarding platform moderation actions so that I can trust the platform's fairness._