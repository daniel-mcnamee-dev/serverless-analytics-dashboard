# Serverless E-Commerce Analytics Dashboard (AWS)

A fully serverless cloud analytics dashboard built using AWS services including S3, Athena, Lambda, EventBridge, and API Gateway.

This project simulates an e-commerce analytics pipeline where raw CSV sales data is stored in Amazon S3, queried using Amazon Athena, processed by AWS Lambda functions, and visualised in a frontend dashboard using Chart.js.

The architecture was designed around serverless principles:
- no dedicated servers
- automated scheduled data processing
- event-driven execution
- scalable cloud-native analytics

---

# Features

- Serverless analytics pipeline using AWS
- Athena SQL querying on raw CSV data
- Automated scheduled data processing with EventBridge
- Reusable Lambda helper for Athena query execution
- JSON transformation pipeline
- REST API endpoints via API Gateway
- Interactive frontend dashboard using Chart.js
- KPI calculations and sales analytics
- Product performance reporting
- Regional revenue breakdown
- Monthly and quarterly sales visualisation

---

# AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Stores raw CSV datasets and processed JSON outputs |
| Amazon Athena | Executes SQL queries directly on S3 data |
| AWS Lambda | Processes analytics queries and transforms results |
| Amazon EventBridge | Schedules automated data refreshes |
| Amazon API Gateway | Exposes Lambda data through HTTP endpoints |
| Chart.js | Frontend chart visualisation |
| JavaScript | Backend Lambda functions and frontend dashboard |

---

# System Architecture

The dashboard follows a serverless ETL-style analytics workflow.

1. Raw CSV sales datasets are uploaded to Amazon S3
2. Athena executes SQL queries directly against the S3 data
3. Lambda functions process and transform query results
4. Processed JSON files are written back into S3
5. EventBridge automatically schedules data refreshes
6. API Gateway exposes endpoints for frontend access
7. The frontend dashboard fetches and visualises the analytics data

---

# Full Architecture Diagram

![Architecture Diagram](Screenshots/01.%20ArchitectureDiagram.png)

---

# Frontend Dashboard

The frontend dashboard was built using HTML, CSS, JavaScript, and Chart.js.

The dashboard visualises:
- monthly sales trends
- quarterly revenue
- regional revenue distribution
- top-performing products
- KPI metrics

## Main Dashboard View

![Main Dashboard](Screenshots/02.%20DashboardOverview.png)

## Regional Sales and KPI Dashboard

![Regional Sales Dashboard](Screenshots/03.%20RegionalSalesAndKPIs.png)

## Product Performance Dashboard

![Product Dashboard](Screenshots/04.%20TopProductsAnalytics.png)

---

# API Gateway Integration

API Gateway exposes the processed analytics data through HTTP endpoints which are consumed by the frontend dashboard.

## API Gateway Configuration

![API Gateway](Screenshots/05.%20APIGatewayOverview.png)

---

# Automated Scheduling with EventBridge

Amazon EventBridge automatically triggers Lambda functions on a schedule to refresh analytics data.

This removes the need for manual execution and keeps dashboard metrics updated automatically.

## EventBridge Scheduled Rule

![EventBridge Rule](Screenshots/06.%20EventBridgeTargets.png)

---

# Reusable Athena Query Helper (Lambda)

Each Lambda function reused a shared helper method responsible for:
- starting Athena queries
- polling execution status
- retrieving query results
- transforming Athena rows into usable JSON objects

This abstraction removed duplicated logic across Lambda functions and simplified the analytics workflow.

```javascript
async function runQuery(query) {

  console.log("Starting Athena query execution");

  const params = {
    QueryString: query,
    QueryExecutionContext: {
      Database: DATABASE
    },
    ResultConfiguration: {
      OutputLocation: OUTPUT_LOCATION
    }
  };

  // Start Athena query
  const start = await athena.send(
    new StartQueryExecutionCommand(params)
  );

  const executionId = start.QueryExecutionId;

  console.log(
    "Query started with Execution ID:",
    executionId
  );

  let state = "RUNNING";

  // Poll until query finishes
  while (
    state === "RUNNING" ||
    state === "QUEUED"
  ) {

    await new Promise(resolve =>
      setTimeout(resolve, 1000)
    );

    const res = await athena.send(
      new GetQueryExecutionCommand({
        QueryExecutionId: executionId
      })
    );

    state =
      res.QueryExecution.Status.State;

    console.log("Current query state:", state);
  }

  // Handle failures
  if (state !== "SUCCEEDED") {
    throw new Error(
      `Athena query failed with state: ${state}`
    );
  }

  // Retrieve results
  const results = await athena.send(
    new GetQueryResultsCommand({
      QueryExecutionId: executionId
    })
  );

  const rows = results.ResultSet.Rows;

  // Extract column headers
  const headers = rows[0].Data.map(
    col => col.VarCharValue
  );

  // Convert rows into array of objects
  return rows.slice(1).map(row => {

    const obj = {};

    row.Data.forEach((col, i) => {
      obj[headers[i]] =
        col.VarCharValue;
    });

    return obj;
  });
}
```

---

# Lambda Processing Functions

Dedicated Lambda functions were created for:
- KPI aggregation
- Monthly revenue analytics
- Quarterly revenue analytics
- Product analytics

Each function:
1. Executes an Athena SQL query
2. Waits for query completion
3. Processes and formats results
4. Saves JSON outputs into S3

## Lambda Function Code

![Lambda Function Code](Screenshots/07.%20LambdaFunctionCode.png)

## Lambda Test Execution

![Lambda Execution Results](Screenshots/08.%20LambdaExecutionResults.png)

---

# Athena Analytics Queries

Amazon Athena was used to execute SQL queries directly against the raw S3 datasets without requiring a traditional database server.

Queries were created for:
- KPI calculations
- Monthly revenue analytics
- Quarterly sales reporting
- Regional revenue distribution
- Top-selling products

## Athena Query Example

![Athena Query](Screenshots/09.%20AthenaTopProductsQuery.png)

## Athena Query Results

![Athena Query Results](Screenshots/10.%20AthenaQueryResults.png)

---

# S3 Data Storage Structure

Raw datasets and processed analytics outputs were organised separately inside Amazon S3.

## Raw CSV Dataset Storage

![S3 Raw Data](Screenshots/11.%20S3RawData.png)

## Processed JSON Analytics Outputs

![S3 Processed Data](Screenshots/12.%20S3ProcessedData.png)

## Full S3 Folder Structure

![S3 Data Structure](Screenshots/13.%20S3DataStructure.png)

---

# AWS Pricing Estimate

The estimated monthly AWS cost for the project remained extremely low due to the serverless architecture and low operational overhead.

## AWS Pricing Calculator Estimate

![AWS Pricing Estimate](Screenshots/14.%20AWSPricingEstimate.png)

---

# Key Technical Concepts Demonstrated

- Serverless architecture
- Event-driven cloud workflows
- Athena SQL analytics
- AWS SDK v3 usage
- Asynchronous polling patterns
- Lambda orchestration
- ETL-style data transformation (Extract, Transform, Load)
- JSON API processing
- Cloud storage design
- Frontend data visualisation
- REST API integration
- Scheduled cloud automation

---

# Project Outcome

This project demonstrates the design and implementation of a complete serverless analytics platform using AWS cloud-native services.

The system successfully:
- processes analytics queries without dedicated servers
- automates scheduled data updates
- transforms Athena query results into frontend-ready JSON
- exposes analytics data through APIs
- visualises business intelligence metrics in an interactive dashboard

The architecture emphasises scalability, automation, low operational overhead, and modular serverless design principles.
