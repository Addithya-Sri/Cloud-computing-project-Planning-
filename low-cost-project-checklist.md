# Low-Cost Project Checklist

## Project Version
`PulsePass Lite` is the cheaper version of the original idea.

It is an event RSVP and QR check-in platform for campus events.

## Keep These Services
- `S3` for frontend hosting and files
- `Cognito` for login and roles
- `API Gateway` for APIs
- `Lambda` for backend logic
- `DynamoDB` for data
- `CloudWatch` for logs and monitoring

## Avoid These Services
- `ECS`
- `Fargate`
- `RDS`
- `Redis`
- real payment integrations
- multiple environments like `dev`, `staging`, and `prod`

## Must-Have Features
- user signup and login
- role-based access
- event listing page
- organizer event creation page
- registration flow
- admin dashboard
- Terraform setup
- logs and monitoring

## Nice-To-Have Features
- QR code for event entry
- event image upload
- downloadable pass
- email confirmation

## Weekly Plan
### Week 1
- create AWS account
- set billing alerts
- create Git repo
- prepare Terraform files

### Week 2
- build frontend pages
- set up Cognito login
- create user roles

### Week 3
- build API Gateway routes
- create Lambda functions
- create DynamoDB tables
- connect frontend to backend

### Week 4
- build organizer dashboard
- build admin dashboard
- test registration flow

### Week 5
- enable CloudWatch logs
- add alarms
- clean UI
- run small load tests

### Week 6
- fix bugs
- take screenshots
- prepare final presentation
- explain cost and architecture

## Budget Rules
- stay under `$10`
- aim for `$0-$5` if usage is low
- use one AWS region only
- keep one environment only
- delete unused resources quickly
- do not upload large files

## Presentation Talking Points
- why serverless is cheaper for students
- why DynamoDB is cheaper than running a database server
- how Cognito saves time and security work
- how CloudWatch helps monitor the platform
- how the system can still scale during event registrations
