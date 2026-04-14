# TECHNICAL DOCUMENTATION: AI Meeting-to-Slides Automation
## For IT Team, DevOps, and System Administrators

---

## System Overview

This document provides technical implementation details, troubleshooting guides, and maintenance procedures for the AI Meeting-to-Slides automation system.

**Architecture**: Event-driven serverless workflow using Google Cloud Platform, AssemblyAI transcription, Google GEMINI for analysis, and Google Slides API for presentation generation.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     PRODUCTION WORKFLOW                          │
└─────────────────────────────────────────────────────────────────┘

Meeting Ends (Zoom/Google Meet)
        │
        ├─► Webhook POST to /api/meeting-ended
        │
        ▼
┌──────────────────────┐
│ Cloud Function:      │ (Trigger: HTTP)
│ meeting_webhook      │ Language: Python 3.12
└──────┬───────────────┘ Timeout: 60s, Memory: 512MB
       │
       ├─► Validates payload
       ├─► Downloads recording to GCS
       ├─► Publishes to Pub/Sub topic: "meeting-processing"
       │
       ▼
┌──────────────────────┐
│ Cloud Function:      │ (Trigger: Pub/Sub)
│ process_transcript   │ Timeout: 540s (9 min), Memory: 2GB
└──────┬───────────────┘
       │
       ├─► 1. Extract audio from video (ffmpeg)
       ├─► 2. Call AssemblyAI API for transcription
       ├─► 3. Poll for completion (async)
       ├─► 4. Save transcript to GCS
       ├─► 5. Publish to Pub/Sub: "analysis-ready"
       │
       ▼
┌──────────────────────┐
│ Cloud Function:      │ (Trigger: Pub/Sub)
│ analyze_meeting      │ Timeout: 300s (5 min), Memory: 1GB
└──────┬───────────────┘
       │
       ├─► 1. Load transcript from GCS
       ├─► 2. Call GOOGLE GEMINI API
       ├─► 3. Parse structured JSON response
       ├─► 4. Save insights to GCS
       ├─► 5. Publish to Pub/Sub: "slides-ready"
       │
       ▼
┌──────────────────────┐
│ Cloud Function:      │ (Trigger: Pub/Sub)
│ generate_slides      │ Timeout: 180s (3 min), Memory: 1GB
└──────┬───────────────┘
       │
       ├─► 1. Load insights from GCS
       ├─► 2. Create Google Slides via API
       ├─► 3. Set sharing permissions
       ├─► 4. Generate shareable link
       ├─► 5. Publish to Pub/Sub: "notification-ready"
       │
       ▼
┌──────────────────────┐
│ Cloud Function:      │ (Trigger: Pub/Sub)
│ send_notification    │ Timeout: 60s, Memory: 256MB
└──────┬───────────────┘
       │
       ├─► 1. Compose email with Gmail API
       ├─► 2. Send to meeting participants
       ├─► 3. Optional: Post to Slack
       ├─► 4. Log completion to Cloud Logging
       │
       ▼
    [DONE]
```

---

## Environment Setup

### Prerequisites

1. **Google Cloud Platform Account**
   - Project created with billing enabled
   - APIs enabled: Cloud Functions, Cloud Storage, Pub/Sub, Cloud Logging, Secret Manager
   
2. **Service Accounts**
   ```bash
   # Create service account
   gcloud iam service-accounts create meeting-automation \
     --display-name="Meeting Automation Service Account"
   
   # Grant necessary roles
   gcloud projects add-iam-policy-binding PROJECT_ID \
     --member="serviceAccount:meeting-automation@PROJECT_ID.iam.gserviceaccount.com" \
     --role="roles/storage.objectAdmin"
   
   gcloud projects add-iam-policy-binding PROJECT_ID \
     --member="serviceAccount:meeting-automation@PROJECT_ID.iam.gserviceaccount.com" \
     --role="roles/pubsub.publisher"
   ```

3. **External API Accounts**
   - AssemblyAI API key
   - Anthropic API key
   - Google Workspace service account (for Slides/Gmail)

---

## Configuration Management

### Environment Variables

All configuration is stored in Google Secret Manager for security:

```bash
# Store API keys in Secret Manager
echo -n "ASSEMBLYAI_API_KEY_VALUE" | \
  gcloud secrets create assemblyai-api-key --data-file=-

echo -n "ANTHROPIC_API_KEY_VALUE" | \
  gcloud secrets create anthropic-api-key --data-file=-

echo -n "SLACK_WEBHOOK_URL_VALUE" | \
  gcloud secrets create slack-webhook --data-file=-
```

### Cloud Function Environment Configuration

Each function references secrets via:

```python
from google.cloud import secretmanager

def get_secret(secret_id):
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/PROJECT_ID/secrets/{secret_id}/versions/latest"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")

# Usage in functions
ASSEMBLYAI_KEY = get_secret("assemblyai-api-key")
ANTHROPIC_KEY = get_secret("anthropic-api-key")
```

### Configuration Files

**config.yaml** (stored in each function directory):
```yaml
# Transcription settings
transcription:
  provider: assemblyai
  language: en
  speaker_labels: true
  punctuation: true
  format_text: true

# AI analysis settings
ai_analysis:
  provider: anthropic
  model: gemini-3-flash-preview
  max_tokens: 4000
  temperature: 0.0  # Deterministic output

# Presentation settings
presentation:
  template_id: "GOOGLE_SLIDES_TEMPLATE_ID"
  default_permissions: "anyone_with_link_can_view"
  
# Notification settings
notifications:
  email_from: "ai-automation@company.com"
  slack_channel: "#meeting-summaries"
  send_slack: false  # Set to true to enable

# Storage settings
storage:
  bucket: "meeting-recordings-prod"
  retention_days: 90
  lifecycle_enabled: true
```

---

## Deployment

### Initial Setup

```bash
# 1. Set project
export PROJECT_ID="your-gcp-project-id"
gcloud config set project $PROJECT_ID

# 2. Create storage bucket
gsutil mb -l us-central1 gs://meeting-recordings-prod
gsutil lifecycle set lifecycle.json gs://meeting-recordings-prod

# 3. Create Pub/Sub topics
gcloud pubsub topics create meeting-processing
gcloud pubsub topics create analysis-ready
gcloud pubsub topics create slides-ready
gcloud pubsub topics create notification-ready

# 4. Deploy functions (in order)
cd functions/meeting_webhook
gcloud functions deploy meeting_webhook \
  --runtime python312 \
  --trigger-http \
  --entry-point main \
  --memory 512MB \
  --timeout 60s \
  --region us-central1 \
  --allow-unauthenticated

cd ../process_transcript
gcloud functions deploy process_transcript \
  --runtime python312 \
  --trigger-topic meeting-processing \
  --entry-point main \
  --memory 2GB \
  --timeout 540s \
  --region us-central1

cd ../analyze_meeting
gcloud functions deploy analyze_meeting \
  --runtime python312 \
  --trigger-topic analysis-ready \
  --entry-point main \
  --memory 1GB \
  --timeout 300s \
  --region us-central1

cd ../generate_slides
gcloud functions deploy generate_slides \
  --runtime python312 \
  --trigger-topic slides-ready \
  --entry-point main \
  --memory 1GB \
  --timeout 180s \
  --region us-central1

cd ../send_notification
gcloud functions deploy send_notification \
  --runtime python312 \
  --trigger-topic notification-ready \
  --entry-point main \
  --memory 256MB \
  --timeout 60s \
  --region us-central1
```

### Continuous Deployment

**GitHub Actions workflow** (.github/workflows/deploy.yml):
```yaml
name: Deploy to GCP

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Cloud SDK
        uses: google-github-actions/setup-gcloud@v0
        with:
          service_account_key: ${{ secrets.GCP_SA_KEY }}
          project_id: ${{ secrets.GCP_PROJECT_ID }}
      
      - name: Deploy Functions
        run: |
          ./deploy.sh
```

---

## Monitoring & Logging

### Cloud Logging Queries

**View all workflow executions**:
```
resource.type="cloud_function"
severity>=DEFAULT
textPayload=~"Processing meeting"
```

**Find errors**:
```
resource.type="cloud_function"
severity>=ERROR
timestamp>="2026-04-01T00:00:00Z"
```

**Track specific meeting**:
```
resource.type="cloud_function"
jsonPayload.meeting_id="MEETING_ID_HERE"
```

### Custom Metrics

Set up Cloud Monitoring dashboards with these metrics:
- Function invocation count (by function name)
- Function execution time (95th percentile)
- Error rate (errors / total invocations)
- API call latency (AssemblyAI, Anthropic, Google Slides)
- Storage usage (GCS bucket size)

### Alerting Policies

**Critical Alerts** (PagerDuty):
```yaml
- name: High Error Rate
  condition: error_rate > 10% for 5 minutes
  severity: critical
  
- name: Function Timeout
  condition: function_execution_time > max_timeout
  severity: critical
```

**Warning Alerts** (Slack):
```yaml
- name: Elevated Latency
  condition: p95_latency > 120s for 10 minutes
  severity: warning
  
- name: Storage Growing Fast
  condition: storage_growth > 20GB/day
  severity: warning
```

---

## Troubleshooting

### Common Issues

#### 1. Transcription Fails

**Symptoms**: Function times out, no transcript generated

**Diagnosis**:
```bash
# Check AssemblyAI status
curl -H "authorization: YOUR_API_KEY" \
  https://api.assemblyai.com/v2/transcript/TRANSCRIPT_ID

# Check function logs
gcloud functions logs read process_transcript --limit 50
```

**Solutions**:
- Verify audio extraction succeeded (check GCS for .wav file)
- Confirm AssemblyAI API key is valid
- Check if audio file is corrupted (download and test locally)
- Increase function timeout if meeting is very long

#### 2. AI Analysis Returns Invalid JSON

**Symptoms**: `generate_slides` function fails with JSON parse error

**Diagnosis**:
```bash
# View the raw GEMINI response
gsutil cat gs://meeting-recordings-prod/raw_responses/MEETING_ID_response.txt
```

**Solutions**:
- Add JSON validation and retry logic
- Adjust prompt to be more explicit about JSON format
- Implement fallback to extract partial JSON
- Log malformed responses for prompt tuning

#### 3. Slides Not Created

**Symptoms**: Presentation link not generated

**Diagnosis**:
```bash
# Check service account permissions
gcloud projects get-iam-policy PROJECT_ID \
  --filter="bindings.members:serviceAccount:meeting-automation@*"

# Test Google Slides API manually
python test_slides_api.py
```

**Solutions**:
- Verify service account has slides.editor role
- Confirm OAuth scopes include `https://www.googleapis.com/auth/presentations`
- Check if template ID is valid
- Ensure Google Slides API is enabled

#### 4. Notifications Not Sent

**Symptoms**: Users don't receive emails

**Diagnosis**:
```bash
# Check Gmail API quota
gcloud services quota list --service=gmail.googleapis.com

# View notification function logs
gcloud functions logs read send_notification --limit 20
```

**Solutions**:
- Verify Gmail API quota not exceeded (100/second)
- Check email addresses are valid
- Confirm sender email is authorized
- Test with a different recipient

---

## Maintenance Procedures

### Daily Tasks (Automated)

**Monitoring Dashboard Review**:
- Check error rate < 2%
- Verify processing times within SLA
- Confirm storage growth is expected

**Log Aggregation**:
```bash
# Daily summary report
gcloud logging read \
  "resource.type=cloud_function AND timestamp>=$(date -d '1 day ago' +%Y-%m-%dT00:00:00Z)" \
  --format=json \
  --limit=1000 | jq '.[] | select(.severity=="ERROR")'
```

### Weekly Tasks

**Secret Rotation Check**:
```bash
# List secrets and last rotation date
gcloud secrets list --format="table(name,replication.automatic)"
```

**Cost Analysis**:
```bash
# Generate cost report
gcloud billing accounts list
gcloud billing projects describe PROJECT_ID
# Review in Cloud Billing console
```

**Performance Optimization**:
- Review function cold start times
- Analyze token usage for GEMINI
- Check for any unnecessary API calls

### Monthly Tasks

**Dependency Updates**:
```bash
# Update all function dependencies
pip list --outdated
pip install --upgrade anthropic google-cloud-storage python-pptx

# Update requirements.txt in each function
pip freeze > requirements.txt
```

**Capacity Planning**:
- Review meeting volume trends
- Project next month's costs
- Adjust quotas if needed

**Security Audit**:
```bash
# Review IAM permissions
gcloud projects get-iam-policy PROJECT_ID --format=json

# Check for overly permissive access
# Review Secret Manager access logs
```

### Quarterly Tasks

**API Key Rotation**:
```bash
# Rotate all API keys
# 1. Generate new keys from providers
# 2. Update secrets in Secret Manager
# 3. Test with new keys
# 4. Revoke old keys

gcloud secrets versions add assemblyai-api-key --data-file=new_key.txt
gcloud secrets versions disable assemblyai-api-key --version=1
```

**Backup & DR Testing**:
```bash
# Test backup restoration
gsutil cp gs://meeting-recordings-prod/** gs://meeting-recordings-backup/

# Test disaster recovery procedure
# 1. Deploy to DR region
# 2. Verify all functions work
# 3. Document lessons learned
```

---

## Extending the System

### Adding New Features

**Example: Add Sentiment Analysis**

1. **Update AI Analysis Function**:
```python
# In analyze_meeting/main.py
def analyze_with_sentiment(transcript):
    prompt = f"""
    {existing_prompt}
    
    Additionally, analyze sentiment:
    - overall_sentiment: positive/neutral/negative
    - concerns_raised: list of any concerns or risks mentioned
    """
    # ... rest of code
```

2. **Update Slides Template**:
```python
# In generate_slides/main.py
def add_sentiment_slide(prs, insights):
    slide = prs.slides.add_slide(prs.slide_layouts[6])
    # Add sentiment visualization
```

3. **Test & Deploy**:
```bash
# Deploy updated functions
gcloud functions deploy analyze_meeting --source=./analyze_meeting
gcloud functions deploy generate_slides --source=./generate_slides
```

### Integration Points

**Jira Integration**:
```python
# Add to generate_slides function
from jira import JIRA

def create_jira_tasks(action_items):
    jira = JIRA(server=JIRA_SERVER, basic_auth=(USER, API_TOKEN))
    
    for item in action_items:
        issue = jira.create_issue(
            project='PROJ',
            summary=item['action'],
            description=f"Owner: {item['owner']}\nDeadline: {item['deadline']}",
            issuetype={'name': 'Task'}
        )
        logging.info(f"Created Jira task: {issue.key}")
```

**Slack Integration** (already structured, just enable):
```python
# In send_notification/main.py
import requests

def send_slack_notification(meeting_data, slides_link):
    webhook_url = get_secret('slack-webhook')
    
    payload = {
        "text": f"New meeting summary ready: {meeting_data['title']}",
        "blocks": [
            {
                "type": "section",
                "text": {"type": "mrkdwn", "text": f"*{meeting_data['title']}*\n{slides_link}"}
            }
        ]
    }
    
    requests.post(webhook_url, json=payload)
```

---

## Performance Tuning

### Optimization Strategies

**1. Cold Start Reduction**:
```yaml
# Use minimum instances to keep functions warm
gcloud functions deploy FUNCTION_NAME \
  --min-instances=1 \
  --max-instances=10
```

**2. Parallel Processing**:
```python
# Process multiple meetings concurrently
from concurrent.futures import ThreadPoolExecutor

def process_batch(meeting_ids):
    with ThreadPoolExecutor(max_workers=5) as executor:
        executor.map(process_single_meeting, meeting_ids)
```

**3. Caching**:
```python
# Cache template for reuse
from functools import lru_cache

@lru_cache(maxsize=1)
def get_template():
    return slides_service.presentations().get(
        presentationId=TEMPLATE_ID
    ).execute()
```

**4. Token Optimization**:
```python
# Reduce unnecessary tokens in prompts
# Before: Long example-heavy prompt (500 tokens)
# After: Concise instruction-only prompt (150 tokens)
# Savings: 70% reduction in input costs
```

---

## Security Best Practices

### Access Control

**Principle of Least Privilege**:
```bash
# Service account should only have necessary permissions
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SA_EMAIL" \
  --role="roles/storage.objectViewer"  # Not objectAdmin unless needed
```

### Data Protection

**Encryption**:
- Data at rest: Google-managed encryption keys (automatic)
- Data in transit: TLS 1.3 for all API calls
- Secrets: Encrypted in Secret Manager

**Access Logging**:
```bash
# Enable data access logs for audit
gcloud logging sinks create meeting-audit-logs \
  storage.googleapis.com/audit-logs-bucket \
  --log-filter='protoPayload.methodName:("storage.objects.get" OR "storage.objects.create")'
```

### Compliance

**GDPR Compliance**:
- Data retention: 90 days (configurable)
- Right to deletion: Delete all user data on request
- Data portability: Export meetings in standard formats

**CCPA Compliance**:
- Opt-out mechanism for California users
- Data inventory and classification
- Third-party data sharing disclosure

---

## API Rate Limits

### Known Limits

| Service | Limit | Mitigation |
|---------|-------|------------|
| AssemblyAI | 100 concurrent requests | Queue with Pub/Sub |
| GEMINI | Varies by tier | Implement exponential backoff |
| Google Slides API | 300 requests/minute | Batch operations |
| Gmail API | 100 messages/second | Throttle with delay |

### Handling Rate Limits

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=4, max=10)
)
def call_api_with_retry(api_function, *args, **kwargs):
    try:
        return api_function(*args, **kwargs)
    except RateLimitError:
        logging.warning("Rate limit hit, retrying...")
        raise
```

---

## Cost Optimization

### Current Spend Analysis

**Monthly costs at 20 meetings/month**:
- Infrastructure: $2.44
- Transcription: $13.50
- AI Analysis: $1.58
- **Total: $17.52/month**

### Reduction Strategies

**1. Use Regional Resources**:
```bash
# Deploy in same region to avoid egress charges
--region=us-central1  # All resources in same region
```

**2. Optimize Function Memory**:
```bash
# Right-size memory (costs scale with memory)
# Before: 2GB for all functions
# After: 
#   - Webhook: 512MB (-75%)
#   - Transcription: 2GB (required)
#   - Analysis: 1GB (-50%)
#   - Slides: 1GB (-50%)
#   - Notification: 256MB (-87.5%)
```

**3. Batch Processing**:
```python
# Process multiple meetings together
def batch_process(meeting_ids):
    # Single GEMINI API call for multiple summaries
    # Reduces API overhead by ~40%
```

---

## Runbook: Production Incidents

### Severity Levels

**P0 - Critical** (Entire system down)
- Response time: Immediate
- Escalation: Page on-call engineer

**P1 - High** (Major functionality impaired)
- Response time: 15 minutes
- Escalation: Notify team lead

**P2 - Medium** (Degraded performance)
- Response time: 1 hour
- Escalation: Email team

**P3 - Low** (Minor issue)
- Response time: Next business day
- Escalation: Ticket only

### Incident Response Procedure

1. **Acknowledge**: Respond to alert within SLA
2. **Assess**: Determine severity and scope
3. **Communicate**: Notify stakeholders
4. **Mitigate**: Apply temporary fix if possible
5. **Resolve**: Implement permanent solution
6. **Document**: Post-mortem within 48 hours

---

## Contact Information

**Primary On-Call**: DevOps Team  
- Slack: #devops-oncall  
- PagerDuty: meeting-automation-service  

**Secondary Escalation**: Engineering Manager  
- Email: eng-manager@company.com  
- Phone: +1-555-0100  

**Third-party Vendor Support**:
- AssemblyAI: support@assemblyai.com
- Anthropic: support@anthropic.com
- GCP Support: Cloud Console → Support

---

*Last Updated: April 2026*  
*Version: 1.0*  
*Document Owner: Platform Engineering Team*
