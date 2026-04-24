# Jira Ticket Skill

## Summary
Write a concise action-oriented summary of the bug. Start with a verb. Max 200 chars.
Example: "Fix crash when submitting checkout form on iOS 17"

## Description Structure

### Problem
Describe what is broken. Use exact wording from the issue.

### Steps to Reproduce
List exact steps to reproduce. Number them.

### Expected Behavior
What should happen.

### Actual Behavior
What actually happens.

### Environment
Device, OS version, app version, browser — whatever is relevant.

### Attachments
Include any screenshots or links from comments using Jira image syntax: !url!
Include any links using Jira link syntax: [text|url]

## Notes
- Do not invent information not present in the source
- If a section has no data, write "Not specified in source"
- Confidence should be low if steps to reproduce are missing
- Confidence should be high if all sections have clear data from the issue or comments
