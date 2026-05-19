# Audience-Specific Section Templates

Each audience needs documentation written from their perspective — what they care about, the language they use, the depth they need, and the visuals that help them most.

---

## Section 8A: Marketing Team Guide

**Goal:** Help marketing understand the module's value proposition, capabilities, and competitive differentiators so they can talk about it confidently with customers, prospects, and partners.

**Tone:** Benefit-oriented, energetic, non-technical. Focus on outcomes, not mechanics.

**Length:** 2–4 pages.

### Template Structure

#### What [Module Name] does for your customers
Write 2–3 paragraphs answering: What customer pain does this solve? What can customers accomplish with it that they couldn't before (or couldn't do as easily)?

#### Key value propositions
4–6 bullet points, each structured as: **[Feature name]**: [Benefit statement]. Keep under 25 words each.

Example (for a Posts module):
- **Scheduled posting**: Reach your audience at the perfect moment without being glued to your desk
- **Multi-platform support**: Publish to Facebook, Instagram, and LinkedIn in one click instead of three

#### Use cases
3–5 real-world scenarios. For each:
- Title (short, outcome-focused)
- Who this helps (persona)
- The scenario (2–3 sentences)
- The result (measurable outcome where possible)

Example:
**"Never miss the morning rush"**
*Who it helps:* Restaurant owners
*Scenario:* Maria runs a busy café. She wants her daily specials post to go live at 7am every day, but she's usually prepping food at that time.
*Result:* Maria schedules a week of posts on Sunday evening. Her specials appear at 7am every morning without her touching a phone.

#### Competitive differentiators
What makes this module better than alternatives? Table format:

| Feature | Our Module | Competitor A | Competitor B |
|---|---|---|---|
| Scheduled posting | ✅ | ✅ | ❌ |
| Bulk upload | ✅ | ❌ | ✅ |
| Real-time preview | ✅ | ❌ | ❌ |

#### Messaging cheat sheet
Quick-reference for sales conversations:

| Situation | What to say |
|---|---|
| Prospect asks "how does scheduling work?" | "[One-sentence plain language answer]" |
| Prospect objects "we already have a tool for that" | "[Differentiator response]" |
| Prospect asks about pricing | "[Where to refer them]" |

#### Visual suggestions
- Icon-and-label infographic of 4–6 key features
- "Before/after" diagram showing manual process vs. using the module
- Customer journey map showing where this module adds value

---

## Section 8B: Product Team Guide

**Goal:** Give product managers everything they need to make decisions about, prioritize work on, and communicate about this module.

**Tone:** Analytical, structured. Focus on behavior, edge cases, and product decisions.

**Length:** 4–8 pages.

### Template Structure

#### Product overview
What user need does this address? What product strategy does it support?

#### Feature inventory
Complete table of all features:

| Feature | Description | Status | Audience | Notes |
|---|---|---|---|---|
| Scheduled posts | Create posts with a future publish time | GA | All users | Max 60 days ahead |
| Recurring posts | Auto-repeat a post on a schedule | Beta | Pro only | Weekly/monthly only |

#### User journeys (by persona)
For each primary user type:
- Who they are (2–3 sentence persona)
- Their goal
- The journey through the module (step-by-step)
- Pain points and how the module addresses them
- Failure scenarios they might encounter

#### Edge cases and boundary conditions
This is critical for product. A numbered list of all known edge cases:

```
1. User schedules a post, then the connected account is disconnected before the post publishes
   → Post fails with error POST_403. User is notified by email. Post remains in "scheduled" state and can be rescheduled.

2. User tries to schedule 1,000 posts in one batch upload
   → Batch is accepted, but processing is queued. User sees "Processing..." status. Completion within 30 minutes.
```

#### Product metrics and success criteria
- Key metrics this module affects (engagement rate, posting frequency, churn, etc.)
- Current baseline (if known)
- Target state
- How to measure success

#### Known limitations
Honest list of what the module can't do. Critical for product planning.

#### Decision log
Key product decisions made during development, and why. Helps future PMs understand intent.

| Decision | Rationale | Date | Alternatives considered |
|---|---|---|---|
| Max scheduling window: 60 days | Reduces stale content and API token expiry issues | 2024-03 | 30 days, unlimited |

#### Roadmap context
What's coming next for this module? What's been descoped and why?

---

## Section 8C: Non-Technical User Guide

**Goal:** Help everyday users understand how to use the module confidently without needing any technical background.

**Tone:** Warm, clear, encouraging. Like a knowledgeable friend explaining something.

**Length:** 4–6 pages.

### Template Structure

#### Welcome / What you can do with [Module Name]
Short introduction (3–5 sentences). Emphasize what becomes possible.

#### Before you start: what you'll need
A simple checklist. No jargon. E.g., "A Facebook Business account" not "OAuth token."

#### Getting started: step by step
Numbered steps with plain descriptions. For each step:
- What to do
- What you'll see
- Why this step matters (brief — 1 sentence)

Example:
```
Step 1: Choose where to post
Click "Select Platform" and choose the social network you want to publish to.
You'll see a list of the accounts you've connected. If you don't see your account, see "Connecting a new account" below.
```

Include placeholder descriptions for screenshots (e.g., "[Screenshot: Platform selection dropdown with Facebook, Instagram, LinkedIn listed]") — or describe what users should see in the UI.

#### Common tasks
Short how-to guides for the 4–6 most common things users do:
- "How to schedule a post"
- "How to edit a scheduled post"
- "How to see what's been posted"
- "How to delete a post"

#### What to expect: what happens when…
Address the natural questions users have:

- "What happens after I click 'Schedule'?" → [Answer]
- "How will I know if my post didn't publish?" → [Answer]
- "Can I change a post after I've scheduled it?" → [Answer]

#### Troubleshooting common problems
| Problem | What it usually means | What to do |
|---|---|---|
| "Post failed to publish" | Your connected account may have expired | Reconnect your account and reschedule |
| "I can't see my post in the list" | It may be filtered — check your date/status filters | Clear filters and search by post text |

#### Tips and best practices
4–6 practical tips. Written like advice from a power user.

#### Getting help
Where to go: support email, help center link, live chat.

---

## Section 8D: Developer Guide

**Goal:** Give engineers everything they need to integrate with, build on, debug, or maintain this module.

**Tone:** Precise, complete, direct. Technical depth is welcome.

**Length:** 6–15 pages.

### Template Structure

#### Quick start (get to working code in 5 minutes)
The fastest path to a working integration. Minimal, commented code example.

```python
# Example: Create and schedule a post
import requests

response = requests.post(
    "https://api.example.com/posts",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={
        "platform": "facebook",
        "content": "Hello, world!",
        "scheduled_at": "2024-03-15T09:00:00Z"
    }
)
print(response.json())
# → {"post_id": "p_abc123", "status": "scheduled", "scheduled_at": "2024-03-15T09:00:00Z"}
```

#### Authentication
- Auth method (API key, OAuth, JWT, etc.)
- How to obtain credentials
- How to pass credentials in requests
- Token expiry and refresh flow (if applicable)
- Scopes / permissions required

#### API reference
For each endpoint:

```
POST /posts
Create and optionally schedule a new post.

Parameters:
  platform     string  required  Platform to post to. One of: "facebook", "instagram", "linkedin"
  content      string  required  Post text. Max 2,000 characters.
  media_urls   array   optional  URLs of images or videos to attach. Max 4.
  scheduled_at string  optional  ISO 8601 datetime. If omitted, posts immediately.

Response:
  post_id      string  Unique identifier for the created post
  status       string  One of: "published", "scheduled", "failed"
  scheduled_at string  The confirmed scheduled time (may differ slightly from input)

Errors:
  400 POST_001  Missing required field: {field}
  400 POST_002  Scheduled time is in the past
  403 POST_403  Platform account not connected or token expired
  429 POST_429  Rate limit exceeded. Retry-After header contains wait time.
```

#### Webhooks (if applicable)
- Event types and when they fire
- Payload structure for each event type
- How to verify webhook signatures
- Retry logic and idempotency

#### SDK / Library usage (if applicable)
Code examples using any official SDK.

#### Data model
Key objects and their fields. Include TypeScript types or JSON schema:

```typescript
interface Post {
  id: string;           // Unique post identifier, e.g., "p_abc123"
  platform: Platform;   // "facebook" | "instagram" | "linkedin"
  content: string;      // Post text content
  status: PostStatus;   // "draft" | "scheduled" | "published" | "failed"
  scheduled_at: string | null;  // ISO 8601, null if not scheduled
  published_at: string | null;  // ISO 8601, null if not yet published
  created_at: string;   // ISO 8601
}
```

#### Integration patterns
Common integration scenarios with full code examples:
- Batch post creation
- Polling for status updates
- Handling failures and retries
- Idempotent post creation

#### Rate limits
| Endpoint | Limit | Window | Behavior when exceeded |
|---|---|---|---|
| POST /posts | 100 | Per minute | 429 with Retry-After |
| GET /posts | 500 | Per minute | 429 with Retry-After |

#### Error handling guide
- Full error code table
- Which errors are retryable vs. permanent
- Recommended retry strategy (exponential backoff example)
- How to interpret error messages

#### Local development & testing
- How to set up a local environment
- Sandbox / staging environment details
- Test credentials
- Mock data and fixtures

#### Deployment notes
- Environment variables required
- Health check endpoints
- Logging format and what to expect
- Common deployment issues

---

## Section 8E: QA / Testing Guide

**Goal:** Give QA engineers everything they need to test this module thoroughly and confidently.

**Tone:** Methodical, exhaustive, test-minded. Include test IDs for traceability.

**Length:** 4–8 pages.

### Template Structure

#### Testing scope
What is in scope for testing? What is explicitly out of scope?

#### Test environment setup
- Required environment configuration
- Test accounts / credentials
- Test data seeding instructions
- How to reset state between test runs

#### Test case matrix — Happy path

| Test ID | Scenario | Preconditions | Steps | Expected Result |
|---|---|---|---|---|
| TC-001 | Schedule a future post | Logged in, platform connected | 1. Create post 2. Set time 3. Click Schedule | Post appears in scheduled list, status = "scheduled" |
| TC-002 | Post publishes at scheduled time | TC-001 completed, time has elapsed | Wait for scheduled time + 60s | Post status = "published", visible on platform |

#### Test case matrix — Validation / Error paths

| Test ID | Scenario | Preconditions | Steps | Expected Result |
|---|---|---|---|---|
| TC-101 | Schedule in the past | Logged in | Set time to 5 minutes ago, submit | Error: "Please choose a future time". Post not created. |
| TC-102 | Empty content | Logged in | Leave content blank, submit | Error: "Post content is required". |
| TC-103 | Disconnected platform | Platform account disconnected | Try to schedule a post | Error: "Account not connected. Please reconnect." |

#### Edge case tests

| Test ID | Scenario | Notes |
|---|---|---|
| TC-201 | Schedule exactly at midnight UTC | Test timezone boundary handling |
| TC-202 | Content with emoji and special characters | Unicode handling |
| TC-203 | Maximum character count (2,000 chars) | Boundary value |
| TC-204 | Maximum character count + 1 (2,001 chars) | Over boundary |
| TC-205 | Concurrent requests: same post submitted twice | Idempotency test |
| TC-206 | Platform API returns 503 during publish | Retry behavior |

#### Performance / load tests
- Expected response times
- Load test scenarios and targets
- Degradation behavior under load

#### Security tests
| Test ID | Scenario | Expected Result |
|---|---|---|
| SEC-001 | Access another user's posts via API | 403 Forbidden |
| SEC-002 | Attempt SQL injection in content field | Input sanitized, no error |
| SEC-003 | Expired token used | 401 Unauthorized |
| SEC-004 | Missing Authorization header | 401 Unauthorized |

#### Regression checklist
Key behaviors to verify on every release:
- [ ] Scheduling creates a post in correct state
- [ ] Scheduled posts publish within 60 seconds of target time
- [ ] Failed posts surface the correct error code
- [ ] Users cannot see or modify other users' posts
- [ ] Rate limits are enforced correctly

#### Bug reporting template
When filing a bug, include:
```
Title: [TC-ID] Brief description
Severity: Critical / High / Medium / Low
Steps to reproduce:
1. ...
2. ...
Expected: ...
Actual: ...
Environment: [Staging / Production / Local]
Test data: [What account, post ID, timestamp, etc.]
```

---

## Section 8F: Support & Operations Guide

**Goal:** Give support engineers and on-call responders quick access to troubleshooting steps, monitoring signals, and escalation paths.

**Tone:** Practical, fast. Optimized for someone reading under pressure.

**Length:** 3–5 pages.

### Template Structure

#### Module health indicators
How to know this module is healthy:
- Key metrics to monitor (post publish success rate, scheduler lag, queue depth)
- Normal baselines
- Alert thresholds

#### Common issues and resolutions
| Symptom | Likely Cause | Diagnostic Steps | Resolution |
|---|---|---|---|
| Posts stuck in "scheduled" state | Scheduler service down | Check scheduler logs, queue depth | Restart scheduler, posts will self-heal |
| "Account not connected" errors spike | OAuth tokens expiring | Check platform API error logs | Notify users to reconnect; investigate token refresh |
| Slow post creation API | Database contention | Check DB query times | Scale read replicas; engage on-call DBA |

#### Runbooks
Link or inline steps for top 3–5 operational tasks:
1. How to manually trigger a stuck post
2. How to bulk-fail posts for a disconnected account
3. How to roll back a bad deployment
4. How to check scheduler queue health

#### Escalation path
| Tier | Who | When to escalate | How to contact |
|---|---|---|---|
| L1 Support | Support engineers | User reports issue | Internal Slack #support |
| L2 | Platform team | Technical issue confirmed | Pagerduty |
| L3 | Engineering lead | Data loss or security incident | Emergency contact list |

#### Known limitations (operational)
Things support should communicate proactively to affected users.
