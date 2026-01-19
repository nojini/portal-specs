# Story 6.8: Performance Validation (20 Users) [Backend]

## Story

**As a** DevOps engineer,
**I want** the system to handle 20 concurrent users,
**So that** it meets NFR-13 scalability requirements.

## Status

- **Epic:** 6 - Miro & Polish
- **Sprint:** Implementation Phase
- **Points:** 5
- **Repo:** `gto-agile-tooling-portal-backend`

## Acceptance Criteria

### AC1: Load Test Script Exists

**Given** the project needs performance validation
**When** I look in `scripts/load_test.py`
**Then** a load test script exists using locust

### AC2: Concurrent User Simulation

**Given** a load test script exists
**When** I run it with 20 concurrent simulated users
**Then** each user completes a full journey (start → respond → resolve)

### AC3: Session Start Performance

**Given** 20 concurrent requests hit `/api/session/start`
**When** load test runs
**Then** 95th percentile response time is under 6 seconds (NFR-01)

### AC4: No Resource Exhaustion

**Given** 20 concurrent sessions are active
**When** each progresses through flow steps
**Then** no requests fail due to resource exhaustion

### AC5: Performance Reporting

**Given** load test completes
**When** results are analyzed
**Then** report shows: p50, p95, p99 latencies, error rate, throughput

## Technical Details

### Files to Create

1. **`scripts/load_test.py`** - Locust-based load test script
2. **`scripts/requirements-load-test.txt`** - Dependencies for load testing
3. **`tests/load/README.md`** - Documentation for running load tests

### Implementation Notes

1. **Locust Setup:**
   - Use locust library for load testing
   - Define user behavior simulating complete session journeys
   - Configure 20 concurrent users

2. **User Journey:**
   ```python
   class SessionUser(HttpUser):
       @task
       def complete_journey(self):
           # 1. Start session with tool selection
           # 2. Respond with issue description
           # 3. Continue through flow steps
           # 4. Verify completion
   ```

3. **Test Scenarios:**
   - All 4 tools (Confluence, Jira, Jira Align, Miro)
   - Various issue types per tool
   - Include flow completion and ticket creation

4. **Metrics Collection:**
   - Response time percentiles (p50, p95, p99)
   - Error rate
   - Requests per second
   - Active users over time

5. **Running the Test:**
   ```bash
   cd scripts
   pip install -r requirements-load-test.txt
   locust -f load_test.py --headless -u 20 -r 5 --run-time 60s --host http://localhost:8000
   ```

### Pattern Reference

- Mock services ensure consistent behavior under load
- Session store handles concurrent access
- Flow engine processes multiple flows simultaneously

## Dependencies

- All session endpoints implemented (Stories 1.6, 1.7, 1.8)
- All tool flows implemented (Epics 2a, 4, 5, 6)
- Mock services operational

## Test Plan

1. **Load Test Execution:**
   - Run with 20 concurrent users for 60 seconds
   - Verify all journeys complete
   - Check no errors from resource exhaustion

2. **Performance Targets:**
   - p95 response time < 6 seconds
   - Error rate < 1%
   - All users complete at least one journey

3. **Documentation:**
   - README with instructions to run load tests
   - Sample output showing metrics
