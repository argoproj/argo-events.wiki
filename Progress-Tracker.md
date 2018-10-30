## Welcome to the argo-events progress tracker!

### Milestone: v0.6

* [ ] Custom gateways for: 

  * - [x] Slack
  * - [x] Twitter
  * - [ ] AWS S3
  * - [ ] Google Cloud Pub-Sub
  * - [x] Storage Grid
  * - [ ] Gitlab

* [x] FileWatcher as core gateway
* [x] Kubernetes configmaps as artifact locations for triggers
* [ ] Tutorials on setting up pipelines
* [x] Start gateway containers in correct order. Gateway transformer > gateway processor. Add readiness probe to gateway transformer
* [x] Let user set extra environment variable for sensor pod
* [x] Asciinema recording for setup
* [ ] Retry strategy for sensor and gateway
* [x] If sensor is repeatable then deploy it as deployment else job
* [x] Schedule for calendar gateway in standard cron format
* [x] Allow multiple servers in webhook gateway
* [x] Update shopify's sarama to 1.19.0 to support Kafka 2.0
* [ ] Step-by-Step gateway and sensor installation guide
* [x] Deep dive of controllers
* [x] Refactor escalation K8 event creation 
* [x] Standard 5 field cron expression in calendar gateway 
