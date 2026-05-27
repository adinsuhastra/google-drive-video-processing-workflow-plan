# Workflow Scope

## Target Opportunity

n8n Community opportunity:
https://community.n8n.io/t/request-for-n8n-workflow-automation-google-drive-video-processing/292947

## Goal

Plan a safe Google Drive video processing workflow that can detect uploaded video-related files and prepare them for downstream processing without unnecessarily downloading large videos to a low-resource VPS.

## Assumed Input

A Google Drive folder receives upload batches that may include:

- one video file
- one thumbnail image
- one hashtags text file
- one tags text file
- optional notes or metadata files

The workflow should treat each batch as incomplete until required files are present and validated.

## Assumed Output

The workflow should produce a structured processing record that includes:

- batch ID
- Drive file IDs
- file names
- MIME types
- file sizes
- validation status
- processing status
- deletion eligibility
- error notes

The workflow should not delete any file until success criteria are clearly confirmed.

## Important Scope Questions

Before implementation, ask the client:

1. What exact folder structure will be used?
2. How should the workflow know which video, thumbnail, tags, and hashtags belong together?
3. Are tags and hashtags separate files, file descriptions, Drive metadata, or naming conventions?
4. Where should processed output go?
5. What system actually processes or publishes the video?
6. Does the workflow need to upload to another platform?
7. Can that destination accept Google Drive file IDs or share links instead of file bytes?
8. What is the maximum expected file size?
9. What file types should be accepted?
10. What should happen if only some required files are present?
11. What should happen if the same file is uploaded twice?
12. What conditions must be true before deleting files from Google Drive?
13. Should there be manual approval before deletion?
14. Who owns Google Drive credentials and OAuth consent?
15. Is a test folder available with fictional or disposable files?

## Out of Scope for This Artifact

- Live Google Drive API setup
- OAuth credential handling
- Real file downloads
- Real video processing
- Real file deletion
- Client account login
- Production n8n workflow delivery

## Suggested First Milestone

Create a planning/test document that defines:

- required file package shape
- metadata fields to collect
- no-download processing strategy
- duplicate prevention rules
- error and retry behavior
- deletion approval criteria

Only after that should a real n8n implementation be scoped.
