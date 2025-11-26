# Hospital Billing AI Agent - n8n Project

## Project Overview

**Objective**: Build an AI-powered agent to automate hospital billing workflows including patient data processing, medical coding, insurance verification, claim generation, and payment tracking.

**Status**: Practice/Learning Project  
**Priority**: Cost Optimization  
**Tech Stack**: n8n, Docker, Claude/ChatGPT APIs, PostgreSQL

---

## Architecture Design

### High-Level Components

```
Patient Data Input → AI Processing Layer → Billing System → Insurance API → Payment Tracking
                            ↓
                    n8n Workflow Engine
                            ↓
                    LLM (Claude/GPT) ← Knowledge Base
```

### Core Workflow Phases
1. **Data Ingestion** - Receive patient encounter data
2. **Medical Coding** - AI extracts and suggests ICD-10, CPT codes
3. **Claim Generation** - Create standardized claim forms (HCFA-1500, UB-04)
4. **Insurance Verification** - Validate coverage and eligibility
5. **Claim Submission** - Format and submit to payers
6. **Payment Reconciliation** - Track payments and denials
7. **Follow-up Management** - Handle rejections and resubmissions

---

## Cost Optimization Strategy

### Free/Cheap Tools to Use

**Database**
- PostgreSQL (Docker container) - FREE
- Alternative: SQLite for ultra-lightweight

**AI/LLM Options** (Pick one approach)
- **Option A**: Claude API Haiku 4 ($0.25/MTok input, $1.25/MTok output)
- **Option B**: OpenAI GPT-4o-mini ($0.150/MTok input, $0.600/MTok output)
- **Option C**: Ollama + Llama 3.1 8B (FREE, runs locally in Docker)
- **Recommended for practice**: Start with Ollama (free), then test with Claude Haiku for production-quality

**Storage**
- Local file system for documents
- MinIO (S3-compatible, Docker) - FREE for local storage

**API Mocking** (for insurance/payer systems)
- Mockoon (Docker) - FREE
- json-server - FREE

**Cost Estimate for 1000 Test Claims**
- With Ollama: $0 (completely free)
- With Claude Haiku: ~$2-5 depending on prompt complexity
- With GPT-4o-mini: ~$1-3

---

## Docker Services Setup

### docker-compose.yml Structure

```yaml
services:
  n8n:
    image: n8nio/n8n
    
  postgres:
    image: postgres:15
    
  ollama:  # Optional: for free local LLM
    image: ollama/ollama
    
  mockoon:  # Mock insurance APIs
    image: mockoon/cli
    
  minio:  # Document storage
    image: minio/minio
```

---

## n8n Workflow Design

### Workflow 1: Patient Encounter Processing

**Trigger Options**
- Webhook (for real-time)
- Schedule (batch processing)
- Email monitoring (for PDF uploads)
- File watcher (for dropped files)

**Steps**
1. **Receive Input**
   - Patient demographics
   - Encounter notes (doctor's notes)
   - Procedures performed
   - Diagnosis information
   - Insurance details

2. **Data Validation**
   - Check required fields
   - Validate format (dates, IDs, etc.)
   - Store in PostgreSQL

3. **AI Medical Coding** (LLM Node)
   - Extract symptoms and diagnoses
   - Suggest ICD-10 codes
   - Map procedures to CPT codes
   - Identify modifiers
   - Calculate units/quantities

4. **Code Verification**
   - Cross-reference with code database
   - Flag ambiguous codes for review
   - Store coding suggestions

5. **Store Results**
   - Update database with codes
   - Generate audit trail

---

### Workflow 2: Insurance Verification

**Steps**
1. **Extract Insurance Info**
   - Payer ID
   - Member ID
   - Policy number
   - Group number

2. **Eligibility Check** (API Call or Mock)
   - Call insurance API
   - Check active coverage
   - Verify benefits for procedures
   - Check deductibles/copays

3. **AI Analysis** (LLM Node)
   - Interpret benefits
   - Flag coverage issues
   - Suggest authorization requirements

4. **Decision Logic**
   - Approved → Proceed to claim generation
   - Denied → Flag for manual review
   - Partial → Calculate patient responsibility

---

### Workflow 3: Claim Generation

**Steps**
1. **Gather Claim Data**
   - Patient info from DB
   - Medical codes from Workflow 1
   - Insurance details from Workflow 2
   - Provider information
   - Facility data

2. **AI Claim Assembly** (LLM Node)
   - Format data for claim form
   - Generate claim narrative
   - Calculate charges
   - Add supporting documentation references

3. **Claim Validation**
   - Check claim completeness
   - Validate against payer rules
   - Run compliance checks

4. **Generate Output**
   - Create EDI 837 file (electronic claim)
   - Or generate PDF HCFA-1500 form
   - Store in document system

5. **Submit Claim**
   - Send to payer API (or mock)
   - Record submission timestamp
   - Store confirmation number

---

### Workflow 4: Payment Tracking & Reconciliation

**Steps**
1. **Monitor Responses** (Schedule/Webhook)
   - Check for EOB (Explanation of Benefits)
   - Receive payment files (EDI 835)
   - Track claim status

2. **AI Payment Analysis** (LLM Node)
   - Parse EOB documents
   - Identify paid/denied/adjusted amounts
   - Extract denial reasons
   - Suggest action items

3. **Update Records**
   - Mark claims as paid/denied/pending
   - Calculate reimbursement rate
   - Track outstanding balances

4. **Follow-up Generation**
   - Create appeal letters for denials
   - Generate patient statements
   - Schedule resubmission tasks

---

### Workflow 5: Denial Management

**Trigger**: Claim denied or partially paid

**Steps**
1. **Analyze Denial**
   - Parse denial code
   - Extract reason
   
2. **AI Appeal Generation** (LLM Node)
   - Generate appeal letter
   - Cite policy language
   - Include supporting documentation
   - Suggest additional codes if needed

3. **Resubmission**
   - Correct original claim
   - Attach appeal documentation
   - Track appeal status

---

## Database Schema

### Tables Structure

```sql
-- patients
id, first_name, last_name, dob, gender, ssn, insurance_id

-- encounters  
id, patient_id, encounter_date, provider_id, facility_id, 
chief_complaint, diagnosis_notes, procedure_notes, status

-- medical_codes
id, encounter_id, code_type (ICD10/CPT), code, description,
confidence_score, ai_suggested, human_verified

-- insurance_info
id, patient_id, payer_name, payer_id, member_id, 
policy_number, group_number, effective_date, termination_date

-- claims
id, encounter_id, claim_number, submission_date, 
claim_amount, paid_amount, status, edi_file_path

-- payments
id, claim_id, payment_date, amount, adjustment_amount,
denial_code, denial_reason, eob_file_path

-- audit_log
id, workflow_id, action, timestamp, user, details
```

---

## LLM Prompt Engineering

### Medical Coding Prompt Template

```
You are a certified medical coder specializing in hospital billing.

ENCOUNTER DETAILS:
- Chief Complaint: {chief_complaint}
- Diagnosis Notes: {diagnosis_notes}  
- Procedures Performed: {procedures}
- Patient Age: {age}
- Gender: {gender}

TASK:
1. Identify all diagnoses and suggest appropriate ICD-10 codes
2. Map all procedures to CPT codes
3. Include any necessary modifiers
4. Provide confidence scores (0-100) for each code
5. Flag any codes that need clarification

OUTPUT FORMAT (JSON):
{
  "diagnoses": [
    {"code": "ICD10-CODE", "description": "...", "confidence": 95}
  ],
  "procedures": [
    {"code": "CPT-CODE", "description": "...", "modifiers": [], "units": 1, "confidence": 90}
  ],
  "clarifications_needed": ["..."],
  "total_estimated_charge": 0.00
}

Provide coding only - no disclaimers about medical advice.
```

### Insurance Verification Prompt Template

```
You are an insurance benefits specialist.

INSURANCE BENEFITS DATA:
{benefits_response}

PROCEDURES REQUESTED:
{procedures_list}

TASK:
1. Determine if procedures are covered
2. Identify prior authorization requirements
3. Calculate patient responsibility
4. Flag any limitations or exclusions

OUTPUT FORMAT (JSON):
{
  "coverage_status": "covered|not_covered|partial",
  "prior_auth_required": true/false,
  "patient_responsibility": {
    "deductible_remaining": 0.00,
    "copay": 0.00,
    "coinsurance_percent": 0
  },
  "recommendations": ["..."]
}
```

### Denial Appeal Prompt Template

```
You are a medical billing appeals specialist.

CLAIM DETAILS:
- Claim Number: {claim_number}
- Service Date: {service_date}
- Procedure: {procedure_description}
- Denial Code: {denial_code}
- Denial Reason: {denial_reason}
- Medical Necessity: {medical_necessity_notes}

TASK:
Write a professional appeal letter addressing the denial reason and arguing for claim payment.

Include:
1. Reference to policy language supporting coverage
2. Medical necessity justification
3. Clinical documentation summary
4. Requested action

Keep formal, factual, and persuasive tone.
```

---

## Implementation Phases

### Phase 1: Foundation (Week 1)
- [ ] Set up Docker environment
- [ ] Deploy n8n, PostgreSQL, Ollama
- [ ] Create database schema
- [ ] Build sample dataset (synthetic patients)
- [ ] Create basic webhook for data input

### Phase 2: Core Workflows (Week 2)
- [ ] Build Workflow 1: Patient encounter processing
- [ ] Integrate LLM for medical coding
- [ ] Test with sample encounters
- [ ] Build database storage nodes
- [ ] Create mock insurance API with Mockoon

### Phase 3: Insurance & Claims (Week 3)
- [ ] Build Workflow 2: Insurance verification
- [ ] Build Workflow 3: Claim generation
- [ ] Create EDI 837 file generation
- [ ] Test end-to-end claim submission

### Phase 4: Payment & Denials (Week 4)
- [ ] Build Workflow 4: Payment tracking
- [ ] Build Workflow 5: Denial management
- [ ] Create reporting dashboard
- [ ] Test complete billing cycle

### Phase 5: Optimization (Ongoing)
- [ ] Improve prompt engineering
- [ ] Add error handling
- [ ] Create monitoring/alerting
- [ ] Build admin UI (optional)

---

## Testing Strategy

### Test Data Generation

**Create Synthetic Patients**
```javascript
// Use in n8n Function node
const patients = [];
for (let i = 0; i < 100; i++) {
  patients.push({
    id: i + 1,
    firstName: faker.person.firstName(),
    lastName: faker.person.lastName(),
    dob: faker.date.birthdate(),
    insurance: {
      payer: faker.helpers.arrayElement(['BlueCross', 'Aetna', 'UnitedHealth']),
      memberId: faker.string.alphanumeric(10)
    }
  });
}
return patients;
```

### Test Scenarios
1. **Happy Path**: Simple outpatient visit, clean codes, approved claim, full payment
2. **Complex Case**: Multiple diagnoses, multiple procedures, requires prior auth
3. **Denial Scenario**: Claim denied for lack of medical necessity
4. **Partial Payment**: Claim paid but at reduced rate
5. **Data Quality Issues**: Missing fields, invalid codes

---

## Monitoring & Observability

### Key Metrics to Track
- Claims processed per day
- Average processing time
- Coding accuracy rate (when compared to human review)
- Claim acceptance rate
- Average reimbursement rate
- Denial rate by reason
- Appeal success rate

### n8n Execution Logging
- Enable workflow execution history
- Set up error workflows
- Create Slack/email alerts for failures
- Log all AI decisions for audit

---

## Security & Compliance Considerations

### Data Protection (Even for Mock Data)
- Use Docker secrets for API keys
- Encrypt sensitive fields in database
- Implement role-based access in n8n
- Audit trail for all data access

### HIPAA Simulation (For Learning)
- PHI handling practices
- Minimum necessary principle
- Secure transmission (HTTPS for webhooks)
- Data retention policies

---

## n8n Best Practices for This Project

### Organization
- Use sub-workflows for reusable logic
- Name nodes clearly (e.g., "Extract ICD-10 Codes" not "Function 1")
- Add sticky notes for documentation
- Group related nodes with frames

### Error Handling
- Add error trigger workflows
- Use Try/Catch patterns with IF nodes
- Implement retry logic for API calls
- Log errors to database

### Performance
- Use batch processing for large datasets
- Implement pagination for database queries
- Cache frequently accessed data
- Use webhooks instead of polling where possible

---

## Alternative Tools to Consider

### If You Want to Expand

**Vector Database for RAG**
- Chroma (FREE, runs in Docker)
- Use for medical coding knowledge base
- Store historical claims as examples

**API Gateway**
- Kong (FREE Community Edition)
- Manage mock APIs more professionally

**Message Queue**
- RabbitMQ or Redis (FREE in Docker)
- Decouple workflows for better scalability

**Frontend/Dashboard**
- Streamlit (Python-based, FREE)
- n8n Forms (built-in, FREE)
- Build simple admin interface

---

## Cost Breakdown: Production Estimate

### For Processing 1000 Claims/Month

**Free Tier Options**
- n8n: Self-hosted (FREE)
- Database: PostgreSQL Docker (FREE)
- LLM: Ollama locally (FREE)
- Storage: Local filesystem (FREE)
**Total: $0/month**

**Low-Cost Paid Tier**
- n8n: Self-hosted (FREE)
- Database: PostgreSQL Docker (FREE)  
- LLM: Claude Haiku API (~$10-20/month for 1000 claims)
- Storage: Local (FREE)
**Total: ~$15/month**

**Comparison to Manual Processing**
- Medical coder salary: ~$40-60k/year ($20-30/hour)
- Time per claim: ~15-30 minutes
- 1000 claims = 250-500 hours = $5,000-15,000
- **AI Agent Cost: $0-15/month**
- **ROI: Massive for practice understanding**

---

## Learning Resources

### Medical Billing Background
- ICD-10-CM code structure
- CPT coding basics  
- HCFA-1500 form fields
- EDI 837 format specification
- Common denial codes

### Technical Skills
- n8n workflow design patterns
- LLM prompt engineering for structured output
- PostgreSQL query optimization
- Docker compose orchestration
- API integration patterns

---

## Next Steps

### Immediate Actions
1. Clone this outline to your Obsidian vault
2. Set up Docker compose file with required services
3. Create database schema in PostgreSQL
4. Build first n8n workflow (patient data input)
5. Test with Ollama for free iterations
6. Refine prompts based on results

### Validation Checkpoints
- [ ] Can I process a patient encounter end-to-end?
- [ ] Does the AI correctly identify medical codes?
- [ ] Can I generate a valid claim format?
- [ ] Is the workflow handling errors gracefully?
- [ ] Am I logging enough data for debugging?

---

## Future Enhancements

### Advanced Features to Add Later
- Prior authorization workflow automation
- Patient payment plan management
- Real-time eligibility verification
- Predictive denial prevention (ML model)
- Multi-language support for patient communications
- Integration with actual EHR systems (FHIR API)
- Natural language query interface for billing staff

### Scaling Considerations
- Move to cloud-hosted n8n (n8n Cloud or AWS)
- Implement message queue for async processing
- Add Redis caching layer
- Set up monitoring with Grafana
- Create backup/disaster recovery plan

---

## Notes & Observations

### What Makes This Practice-Friendly
- Uses free/cheap tools exclusively
- Self-contained in Docker
- No real PHI exposure
- Can run entirely on local machine
- Easy to reset and restart
- Good foundation for portfolio project

### Real-World Adaptations Needed
- Actual insurance APIs require credentials and contracts
- HIPAA compliance has legal requirements
- Production needs redundancy and backups
- Would need certified medical coding review
- Requires integration with existing EHR/billing systems

---

## Related Notes
- [[n8n Workflows]]
- [[AI Agent Patterns]]
- [[Healthcare Automation]]
- [[LLM Integration Strategies]]
- [[Docker Services Setup]]

---

**Tags**: #project #ai-agent #n8n #healthcare #automation #learning  
**Created**: 2024-11-24  
**Status**: Planning Phase