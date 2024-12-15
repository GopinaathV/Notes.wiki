## Lamdba
*  Serverless computing service that lets you run code without provisioning or managing servers. It automatically scales with the number of requests and charges only for the compute time used, making it cost-efficient for event-driven workloads.
### Limitations
*  A Lambda function can only run for a maximum of 15 minutes, or 900 seconds. If the function doesn't complete within this time, the system will terminate it. 
* Default concurrency limit: 1,000 invocations per account, which can throttle workloads if not adjusted.