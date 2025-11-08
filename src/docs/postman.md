# Postman Professional Mastery

## Overview

Postman is more than just an API testing tool - it's a complete API development platform. Master pre-request scripts, tests, environments, workflows, and automation to 10x your productivity.

---

## Phase 1: Beyond the Basics (Week 1)

### Day 1-2: Environment Management

- **Understanding Environments**
  - Global variables vs Environment variables vs Collection variables
  - Variable scope hierarchy
  - When to use each variable type
- **Practical Setup**
  - Create dev, staging, production environments
  - Store API base URLs, auth tokens
  - Use `{{variable}}` syntax effectively
  - Initial values vs Current values (security implications)

- **Hands-On Exercise**

  ```javascript
  // Set environment variable dynamically
  pm.environment.set('token', 'your-token-here');

  // Get variable
  const baseUrl = pm.environment.get('baseUrl');
  ```

### Day 3-4: Pre-Request Scripts Fundamentals

- **What are Pre-Request Scripts?**
  - Execute before sending request
  - Perfect for dynamic data generation
  - Authentication token refresh
  - Request preparation
- **Common Use Cases**
  - Generate timestamps
  - Create UUIDs
  - Calculate signatures (HMAC, JWT)
  - Set dynamic headers
  - Prepare request body data

- **Examples**

  ```javascript
  // Generate timestamp
  pm.environment.set('timestamp', new Date().toISOString());

  // Generate UUID
  const uuid = require('uuid');
  pm.environment.set('requestId', uuid.v4());

  // Dynamic random data
  pm.environment.set(
    'randomEmail',
    `user${Math.random().toString(36).slice(2)}@test.com`,
  );
  ```

### Day 5-7: Test Scripts & Assertions

- **Writing Tests**
  - Status code validation
  - Response time checks
  - Header validation
  - JSON schema validation
  - Content verification
- **Test Examples**

  ```javascript
  // Basic status check
  pm.test('Status is 200', () => {
    pm.response.to.have.status(200);
  });

  // Response time
  pm.test('Response time < 500ms', () => {
    pm.expect(pm.response.responseTime).to.be.below(500);
  });

  // JSON structure
  pm.test('Response has userId', () => {
    const json = pm.response.json();
    pm.expect(json).to.have.property('userId');
  });

  // Save data for next request
  const responseData = pm.response.json();
  pm.environment.set('userId', responseData.id);
  ```

---

## Phase 2: Advanced Scripting (Week 2)

### Day 8-10: Authentication Workflows

- **OAuth 2.0 Flow**
  - Implement token refresh in pre-request
  - Check token expiry
  - Automatic re-authentication
- **Token Refresh Pattern**

  ```javascript
  // Pre-request script for automatic token refresh
  const tokenExpiry = pm.environment.get('tokenExpiry');
  const currentTime = new Date().getTime();

  if (!tokenExpiry || currentTime >= tokenExpiry) {
    pm.sendRequest(
      {
        url: pm.environment.get('authUrl') + '/token',
        method: 'POST',
        header: {
          'Content-Type': 'application/json',
        },
        body: {
          mode: 'raw',
          raw: JSON.stringify({
            client_id: pm.environment.get('clientId'),
            client_secret: pm.environment.get('clientSecret'),
            grant_type: 'client_credentials',
          }),
        },
      },
      (err, response) => {
        if (!err) {
          const data = response.json();
          pm.environment.set('accessToken', data.access_token);
          // Set expiry (current time + expires_in - 60s buffer)
          const expiry = currentTime + data.expires_in * 1000 - 60000;
          pm.environment.set('tokenExpiry', expiry);
        }
      },
    );
  }
  ```

- **JWT Token Handling**
  - Decode JWT tokens
  - Extract claims
  - Validate expiry

### Day 11-13: Data-Driven Testing

- **Using CSV/JSON Files**
  - Collection Runner with data files
  - Iterate through test data
  - Parameterized requests
- **Dynamic Data Generation**
  - Faker.js library usage
  - Generate realistic test data
  - Random but valid data patterns
- **Example with Faker**

  ```javascript
  // Available in Postman's sandbox
  const faker = require('faker');

  pm.environment.set('firstName', faker.name.firstName());
  pm.environment.set('email', faker.internet.email());
  pm.environment.set('phone', faker.phone.phoneNumber());
  pm.environment.set('address', faker.address.streetAddress());
  ```

### Day 14: Chaining Requests

- **Sequential Request Flow**
  - Extract data from response
  - Use in subsequent requests
  - Build complex workflows
- **Workflow Pattern**

  ```javascript
  // Request 1: Create User - Test Script
  const user = pm.response.json();
  pm.environment.set('createdUserId', user.id);

  // Request 2: Get User Details
  // URL: {{baseUrl}}/users/{{createdUserId}}

  // Request 3: Update User - Test Script
  pm.test('User updated successfully', () => {
    pm.response.to.have.status(200);
  });
  ```

---

## Phase 3: Professional Patterns (Week 3)

### Day 15-17: Collection-Level Scripts

- **Collection Pre-Request**
  - Runs before every request in collection
  - Perfect for authentication
  - Common headers setup
  - Logging and debugging
- **Collection Tests**
  - Global test assertions
  - Common validation logic
  - Centralized error handling

- **Inheritance Pattern**

  ```javascript
  // Collection Pre-Request
  pm.request.headers.add({
    key: 'X-Request-ID',
    value: require('uuid').v4(),
  });

  pm.request.headers.add({
    key: 'X-Timestamp',
    value: new Date().toISOString(),
  });

  // Collection Tests
  pm.test('Response is JSON', () => {
    pm.response.to.be.json;
  });

  pm.test('No server errors', () => {
    pm.response.to.not.have.status(500);
  });
  ```

### Day 18-19: Error Handling & Resilience

- **Robust Error Handling**

  ```javascript
  try {
    const response = pm.response.json();
    pm.environment.set('data', JSON.stringify(response));
  } catch (e) {
    console.error('Failed to parse response:', e);
    pm.environment.unset('data');
  }

  // Conditional logic based on response
  if (pm.response.code === 401) {
    console.log('Authentication failed, check credentials');
  } else if (pm.response.code === 429) {
    console.log('Rate limited, wait before retry');
  }
  ```

- **Retry Logic**

  ```javascript
  const maxRetries = pm.environment.get('retryCount') || 0;

  if (pm.response.code >= 500 && maxRetries < 3) {
    pm.environment.set('retryCount', maxRetries + 1);
    setTimeout(() => {}, 1000); // Wait 1 second
    // Re-run the request (requires Collection Runner)
  } else {
    pm.environment.unset('retryCount');
  }
  ```

### Day 20-21: Advanced Request Manipulation

- **Dynamic Request Bodies**

  ```javascript
  // Generate complex request body
  const requestBody = {
    id: pm.variables.replaceIn('{{$guid}}'),
    timestamp: new Date().toISOString(),
    data: {
      user: pm.environment.get('username'),
      action: 'create',
      metadata: {
        source: 'postman',
        version: '1.0',
      },
    },
  };

  pm.request.body.raw = JSON.stringify(requestBody);
  ```

- **Conditional Requests**
  ```javascript
  // Only add header if environment is production
  if (pm.environment.get('env') === 'production') {
    pm.request.headers.add({
      key: 'X-API-Key',
      value: pm.environment.get('prodApiKey'),
    });
  }
  ```

---

## Phase 4: Automation & CI/CD (Week 4)

### Day 22-24: Newman (CLI Runner)

- **Setup Newman**

  ```bash
  npm install -g newman
  npm install -g newman-reporter-htmlextra
  ```

- **Running Collections**

  ```bash
  # Basic run
  newman run collection.json -e environment.json

  # With data file
  newman run collection.json -d data.csv -e env.json

  # Generate HTML report
  newman run collection.json -r htmlextra --reporter-htmlextra-export report.html

  # With iterations
  newman run collection.json -n 10 -d data.json
  ```

- **CI/CD Integration Example (GitHub Actions)**
  ```yaml
  name: API Tests
  on: [push]
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v2
        - name: Install Newman
          run: npm install -g newman
        - name: Run API Tests
          run: newman run collection.json -e prod.json --reporters cli,json
  ```

### Day 25-26: Monitoring & Scheduling

- **Postman Monitors**
  - Schedule collection runs
  - Monitor API health
  - Alert on failures
  - Track performance trends
- **Setup Monitors**
  - Choose collection to monitor
  - Set schedule (hourly, daily, weekly)
  - Configure notifications (email, Slack)
  - Review monitor results

### Day 27-28: Best Practices & Optimization

- **Organization**
  - Folder structure for collections
  - Naming conventions
  - Documentation in requests
  - Use examples for documentation
- **Security Best Practices**
  - NEVER store secrets in Initial Values
  - Use Postman Vault for sensitive data
  - Environment-specific credentials
  - Git ignore environment files
- **Performance**
  - Minimize script complexity
  - Cache computed values
  - Avoid unnecessary pm.sendRequest calls
  - Use Collection Runner efficiently

---

## Professional Workflows

### Workflow 1: E2E User Journey

```
1. Register User (POST /auth/register)
   - Generate random user data
   - Save userId and token

2. Login (POST /auth/login)
   - Use created credentials
   - Update token

3. Get Profile (GET /users/{{userId}})
   - Verify user data

4. Update Profile (PUT /users/{{userId}})
   - Modify user data
   - Validate changes

5. Delete User (DELETE /users/{{userId}})
   - Cleanup
   - Verify deletion
```

### Workflow 2: Payment Processing

```
1. Create Cart (POST /cart)
2. Add Items (POST /cart/items) x3
3. Calculate Total (GET /cart/total)
4. Apply Coupon (POST /cart/coupon)
5. Initiate Payment (POST /payment)
6. Verify Payment (GET /payment/{{paymentId}}/status)
7. Complete Order (POST /orders)
```

### Workflow 3: API Health Check

```
1. Check All Endpoints (ping)
2. Validate Response Times
3. Check Database Connectivity
4. Verify External Service Integration
5. Generate Health Report
```

---

## Practical Scripts Library

### 1. Automatic Timestamp Headers

```javascript
// Pre-request
pm.request.headers.add({
  key: 'X-Timestamp',
  value: Date.now().toString(),
});
```

### 2. HMAC Signature Generation

```javascript
// Pre-request for signed requests
const CryptoJS = require('crypto-js');
const secret = pm.environment.get('apiSecret');
const timestamp = Date.now().toString();
const payload = pm.request.body.raw;

const signature = CryptoJS.HmacSHA256(timestamp + payload, secret).toString();

pm.request.headers.add({ key: 'X-Signature', value: signature });
pm.request.headers.add({ key: 'X-Timestamp', value: timestamp });
```

### 3. Response Schema Validation

```javascript
// Test script
const schema = {
  type: 'object',
  required: ['id', 'name', 'email'],
  properties: {
    id: { type: 'number' },
    name: { type: 'string' },
    email: { type: 'string', format: 'email' },
  },
};

pm.test('Schema is valid', () => {
  pm.response.to.have.jsonSchema(schema);
});
```

### 4. Rate Limit Handling

```javascript
// Test script
const remaining = pm.response.headers.get('X-RateLimit-Remaining');
const reset = pm.response.headers.get('X-RateLimit-Reset');

if (remaining && parseInt(remaining) < 10) {
  console.warn(`Only ${remaining} requests remaining. Resets at ${reset}`);
}
```

### 5. Parallel Request Pattern

```javascript
// Pre-request for aggregating data from multiple endpoints
const requests = [
  { url: pm.environment.get('baseUrl') + '/users', name: 'users' },
  { url: pm.environment.get('baseUrl') + '/posts', name: 'posts' },
];

Promise.all(
  requests.map(
    (req) =>
      new Promise((resolve) => {
        pm.sendRequest(req.url, (err, response) => {
          resolve({ name: req.name, data: response.json() });
        });
      }),
  ),
).then((results) => {
  results.forEach((result) => {
    pm.environment.set(result.name, JSON.stringify(result.data));
  });
});
```

---

## Resources

### Official Resources

- [Postman Learning Center](https://learning.postman.com/)
- [Postman Scripts Reference](https://learning.postman.com/docs/writing-scripts/script-references/postman-sandbox-api-reference/)
- [Postman Community](https://community.postman.com/)

### Libraries Available in Postman Sandbox

- lodash - Utility functions
- moment - Date manipulation
- uuid - Generate UUIDs
- faker - Generate fake data
- cheerio - HTML/XML parsing
- crypto-js - Cryptographic functions
- ajv - JSON schema validator

### Video Tutorials

- Postman YouTube channel
- Valentin Despa's Postman course
- Automation Step by Step

---

## Assessment Checklist

After 4 weeks, you should be able to:

- ✅ Create and manage multiple environments effectively
- ✅ Write pre-request scripts for authentication and data generation
- ✅ Write comprehensive test assertions
- ✅ Chain requests to build complex workflows
- ✅ Implement automatic token refresh
- ✅ Use Collection Runner with data files
- ✅ Generate dynamic test data with Faker
- ✅ Run collections via Newman CLI
- ✅ Integrate Postman tests in CI/CD pipeline
- ✅ Set up monitors for API health checks
- ✅ Implement proper error handling
- ✅ Use advanced scripting (crypto, signatures, etc.)
- ✅ Organize collections professionally
- ✅ Document APIs using Postman

---

## Daily Practice Routine

### Week 1-2: Build API Testing Skills

- **Morning (30 min)**: Create one new request with pre-request and test scripts
- **Afternoon (30 min)**: Practice environment variables and dynamic data
- **Evening (30 min)**: Review and refine scripts

### Week 3-4: Advanced Automation

- **Morning (30 min)**: Build a workflow (5+ chained requests)
- **Afternoon (30 min)**: Practice Newman CLI commands
- **Evening (30 min)**: Experiment with advanced patterns

---

## Real-World Projects

### Project 1: Complete REST API Test Suite

Build a comprehensive test suite for a REST API with:

- User authentication flow
- CRUD operations for multiple resources
- Search and filtering tests
- Error scenario handling
- Data validation tests

### Project 2: CI/CD Integration

- Set up Newman in GitHub Actions/GitLab CI
- Run tests on every commit
- Generate and publish HTML reports
- Fail builds on test failures
- Integrate with Slack notifications

### Project 3: API Monitoring Dashboard

- Create monitors for critical endpoints
- Set up alerting for failures
- Track API performance trends
- Generate weekly reports
- Document incident response procedures

---

## Pro Tips

1. **Use Workspaces**: Separate personal, team, and client work
2. **Version Control**: Export collections to Git regularly
3. **Mock Servers**: Use Postman's mock servers for frontend development
4. **Documentation**: Auto-generate API docs from collections
5. **Snippets**: Save frequently used scripts as snippets
6. **Shortcuts**: Learn keyboard shortcuts (Ctrl+Enter to send)
7. **Collaboration**: Use team workspaces and comments
8. **Variables**: Master the variable scope hierarchy
9. **Console**: Always keep the Postman console open for debugging
10. **Examples**: Add multiple examples for different scenarios

---

## Common Pitfalls to Avoid

❌ Hardcoding values in requests
❌ Not using environments
❌ Ignoring test failures
❌ Over-complicated scripts
❌ Not handling errors gracefully
❌ Storing secrets in collections
❌ Not documenting your collections
❌ Skipping pre-request scripts when needed
❌ Not using Collection Runner for repetitive tests
❌ Forgetting to update environment variables

---

## Next Level After Mastery

- Explore Postman API for programmatic access
- Build custom reporters for Newman
- Create Postman integrations with webhooks
- Study GraphQL testing in Postman
- Learn WebSocket testing
- Contribute to Postman community
- Create public API documentation
- Teach others and write blog posts
