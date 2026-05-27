# Risk and Edge Cases

## Main Risks

### Large File Handling

4K videos up to 8GB can overload a small VPS.

Mitigation:
- use metadata-first handling
- avoid full local download
- confirm whether downstream services can consume Drive file IDs or links
- use a larger worker only if real file bytes are required

### Accidental Deletion

The client wants files deleted after processing.

Mitigation:
- never delete before success confirmation
- add manual approval for early versions
- log all deletion candidates before action
- support a dry-run mode

### Incomplete Upload Batches

Files may arrive at different times.

Mitigation:
- wait until required files are present
- use scheduled recheck or delay
- record `waiting_for_required_file`

### Duplicate Processing

Google Drive triggers or retries may process the same file twice.

Mitigation:
- track file IDs
- track batch IDs
- use processing status records
- block duplicate active processing

### Ambiguous File Grouping

The workflow may not know which video, thumbnail, tags, and hashtags belong together.

Mitigation:
- use naming convention, folder-per-batch, or manifest file
- ask client to define grouping rule
- flag ambiguous files for manual review

### Credential and Privacy Risk

Google Drive OAuth credentials and private videos are sensitive.

Mitigation:
- credentials remain with client
- use redacted screenshots and metadata
- use fictional test files for planning
- do not accept OAuth tokens, passwords, cookies, or API keys

### Downstream Processor Unknown

The client did not specify what system processes or publishes the video.

Mitigation:
- ask what destination requires
- confirm whether it needs file bytes, Drive link, or metadata
- avoid designing deletion until destination success signal is known

## Edge Cases to Ask About

- multiple videos in one folder
- video without thumbnail
- tags file without video
- thumbnail arrives before video
- same file uploaded twice
- file renamed after upload
- file moved between folders
- upload still in progress
- Drive permission changes
- API quota or rate limit
- destination processing fails
- client wants file deleted but output is not verified

## Production Readiness Notes

Before production:

- define exact workflow owner
- define error notification channel
- define retention policy
- define rollback plan
- test with small files first
- test with one large disposable file only after infrastructure review
- keep deletion disabled until client approves test results
