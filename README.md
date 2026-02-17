# AWS-Event-Driven-payment-processing
AWS end-to-end design to process payment Transactions

Specifications
50K transactions per minute
Payment provider occasionally times out
System must not double charge
99.99% availability required

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/d2e82f56-c9b6-4948-b240-e8c04bedcbe1" />

Flow
Client sends request → API Gateway (or ALB)
API validates auth/throttling
Request is placed into SQS (buffer)
Lambda polls SQS and processes messages
If processing fails:
SQS retries based on Visibility Timeout, after maxReceiveCount, message goes to DLQ
DLQ is monitored (CloudWatch Alarm)
Ops can re-drive messages from DLQ after fix (or automated re-drive)

Incoming traffic comes through API Gateway (or ALB). 
The request is placed into SQS to decouple and buffer spikes. 
Lambda consumes from SQS and processes asynchronously. 
If Lambda fails, the message becomes visible again after visibility timeout and retries. After maxReceiveCount, SQS moves it to a DLQ. 
We monitor the DLQ and either re-drive messages or replay them after fixing the root cause, with idempotency controls to prevent duplicate processing
