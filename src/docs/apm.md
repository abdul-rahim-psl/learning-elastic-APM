# Elastic APM Learning Path

## Overview

Application Performance Monitoring (APM) helps you monitor, troubleshoot, and optimize your application's performance in production. Elastic APM provides distributed tracing, metrics, and error tracking.

---

## Phase 1: Foundation (Week 1)

### Day 1-2: Core Concepts

- **What is APM?**
  - Understanding observability pillars: Logs, Metrics, Traces
  - How APM differs from traditional logging
  - Real User Monitoring (RUM) vs Backend Monitoring
- **Elastic Stack Basics**
  - Elasticsearch: Storage and search engine
  - Kibana: Visualization and UI
  - APM Server: Processes and validates data
  - APM Agents: Instrument your application

### Day 3-4: Setup & Configuration

- **Local Development Setup**
  - Install Elastic Stack (Docker recommended)
  - Configure APM Server
  - Set up Kibana APM UI
- **First Integration**
  - Install APM agent for your language (Node.js/NestJS)
  - Basic configuration (service name, environment)
  - Verify data flowing to Kibana

### Day 5-7: Hands-On Practice

- **Project**: Instrument a simple NestJS application
  - Add APM agent to your project
  - Configure environment variables
  - Generate some traffic and view traces
  - Explore the Kibana APM UI

---

## Phase 2: Intermediate Concepts (Week 2)

### Day 8-10: Understanding Traces

- **Distributed Tracing**
  - What is a trace? (End-to-end request flow)
  - What is a span? (Individual operation)
  - Transaction vs Span
  - Trace context propagation across services
- **Transaction Types**
  - HTTP requests
  - Background jobs
  - Database queries
  - External service calls

### Day 11-12: Custom Instrumentation

- **Manual Spans**
  - Creating custom spans for business logic
  - Adding labels/tags to spans
  - Capturing custom metadata
- **Practical Examples**
  ```typescript
  // Example: Custom span for a complex operation
  const span = apm.startSpan('process-payment');
  try {
    // Your business logic
    span?.addLabels({ userId: user.id, amount: payment.amount });
  } finally {
    span?.end();
  }
  ```

### Day 13-14: Metrics & Error Tracking

- **Application Metrics**
  - System metrics (CPU, memory, disk)
  - Runtime metrics (heap, GC, event loop)
  - Custom metrics for business KPIs
- **Error Tracking**
  - Automatic error capture
  - Error grouping and filtering
  - Adding error context
  - Exception handling best practices

---

## Phase 3: Advanced Usage (Week 3)

### Day 15-17: Performance Optimization

- **Analyzing Performance Issues**
  - Reading flame graphs
  - Identifying slow transactions
  - Finding N+1 query problems
  - Detecting memory leaks
- **Key Metrics to Monitor**
  - Response time (avg, p95, p99)
  - Throughput (requests per minute)
  - Error rate
  - Apdex score

### Day 18-19: Distributed Systems

- **Microservices Tracing**
  - Trace context across HTTP calls
  - Message queue instrumentation (RabbitMQ, Kafka)
  - Database connection pooling
- **Service Maps**
  - Understanding service dependencies
  - Identifying bottlenecks between services
  - Analyzing cross-service latency

### Day 20-21: Advanced Configuration

- **Sampling Strategies**
  - When and why to use sampling
  - Transaction sampling rate
  - Adaptive sampling
- **Performance Tuning**
  - Agent overhead optimization
  - Buffer sizes and batch sending
  - Filtering sensitive data
  - Stack trace collection settings

---

## Phase 4: Production & Best Practices (Week 4)

### Day 22-24: Production Deployment

- **Infrastructure**
  - Sizing APM Server and Elasticsearch
  - Security considerations (API keys, TLS)
  - Data retention policies
  - High availability setup
- **CI/CD Integration**
  - Environment-specific configuration
  - Feature flags for APM
  - Deployment markers in Kibana

### Day 25-26: Alerting & Monitoring

- **Setting Up Alerts**
  - Threshold alerts (error rate, latency)
  - Anomaly detection
  - Integration with Slack/PagerDuty
- **Creating Dashboards**
  - Custom Kibana dashboards
  - SLA monitoring
  - Business metrics visualization

### Day 27-28: Best Practices & Optimization

- **Do's**
  - Monitor critical paths in your application
  - Set meaningful service names and versions
  - Use labels for filtering (environment, region)
  - Implement health check endpoints
  - Document your APM strategy
- **Don'ts**
  - Don't capture sensitive data (passwords, tokens)
  - Don't over-instrument (creates noise)
  - Don't ignore agent performance impact
  - Don't forget to test APM in staging first

---

## Practical Projects

### Project 1: E-commerce Checkout Flow

- Instrument complete checkout process
- Track payment processing time
- Monitor inventory service calls
- Set up alerts for failed payments

### Project 2: API Performance Dashboard

- Create custom dashboard for API endpoints
- Track slowest endpoints
- Monitor error rates by endpoint
- Implement SLA tracking (95% under 200ms)

### Project 3: Microservices Observability

- Set up APM for 3+ services
- Implement distributed tracing
- Create service dependency map
- Identify and fix cross-service bottlenecks

---

## Resources

### Official Documentation

- [Elastic APM Overview](https://www.elastic.co/guide/en/apm/guide/current/apm-overview.html)
- [Node.js APM Agent](https://www.elastic.co/guide/en/apm/agent/nodejs/current/index.html)
- [APM Best Practices](https://www.elastic.co/guide/en/apm/guide/current/apm-best-practices.html)

### Tutorials & Articles

- Elastic's official blog
- OpenTelemetry integration guide
- Performance optimization case studies

### Community

- Elastic Community Forums
- GitHub Issues for APM agents
- Stack Overflow (elasticsearch + apm tags)

---

## Assessment Checklist

After 4 weeks, you should be able to:

- ✅ Explain the difference between logs, metrics, and traces
- ✅ Install and configure Elastic APM in a Node.js/NestJS app
- ✅ Create custom spans and add meaningful labels
- ✅ Analyze traces to identify performance bottlenecks
- ✅ Set up alerts for error rates and latency thresholds
- ✅ Implement distributed tracing across multiple services
- ✅ Optimize APM configuration for production
- ✅ Create custom dashboards for business metrics
- ✅ Debug production issues using APM data
- ✅ Understand sampling and when to use it

---

## Tips for Success

1. **Hands-On First**: Don't just read - implement APM in a real project
2. **Start Small**: Begin with basic instrumentation, add complexity gradually
3. **Real Traffic**: Use realistic load testing to generate meaningful data
4. **Daily Practice**: Spend 30 minutes daily exploring Kibana APM UI
5. **Document Findings**: Keep notes on performance patterns you discover
6. **Join Community**: Ask questions in Elastic forums
7. **Experiment**: Break things intentionally to see how APM captures issues

---

## Next Steps After Mastery

- Explore OpenTelemetry as vendor-neutral alternative
- Learn about Elastic Machine Learning for anomaly detection
- Study infrastructure monitoring with Elastic Metricbeat
- Investigate log correlation with APM traces
- Explore Real User Monitoring (RUM) for frontend apps
