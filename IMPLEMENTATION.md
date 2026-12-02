# NEXUS OPS – Kubernetes Web Application

## 1. Objective
Deploy and manage a web application using Kubernetes, expose it through
a Service, configure it using ConfigMaps and Secrets, and automate
background tasks using Jobs and CronJobs.

## 2. Environment
Platform: Killercoda Kubernetes Playground
Application: NEXUS OPS – Kubernetes Control Center
Container image: nginx:alpine
Namespace: nexus-ops
Replicas: 2

## 3. Implementation

1. Created the nexus-ops namespace.
2. Created a ConfigMap named nexus-config containing application
   configuration and the HTML dashboard template.
3. Created an Opaque Secret named nexus-secret containing a
   demonstration API key.
4. Deployed two Nginx application replicas using a Kubernetes Deployment.
5. Injected ConfigMap values and the Secret into the application
   container as environment variables.
6. Exposed the application using a NodePort Service on port 30080.
7. Created nexus-audit-job to execute a one-time infrastructure audit.
8. Created nexus-scheduled-audit CronJob with an every-minute schedule.
9. Introduced an invalid Nginx image tag to reproduce ImagePullBackOff.
10. Diagnosed the failure using kubectl describe and Kubernetes Events.
11. Restored the application using kubectl rollout undo.

## 4. Final Verification

Deployment: 2/2 replicas ready
Application Pods: 2 Running
Secret injection: SUCCESS
HTTP response: 200 OK
One-time Job: Complete (1/1)
CronJob: Scheduled executions verified
Service: NodePort 30080

## 5. Troubleshooting

Problem:
The application replacement Pod entered ImagePullBackOff.

Root cause:
The Deployment referenced the invalid image nginx:invalid-tag.

Resolution:
Used kubectl rollout undo deployment/nexus-web.

Result:
The previous working Deployment revision was restored.
Both application Pods returned to Running status.
The Service returned HTTP 200 OK.

## 6. Conclusion

The NEXUS OPS application was successfully deployed and managed
using Kubernetes. Configuration, secret injection, service exposure,
batch execution, scheduled automation, troubleshooting and recovery
were demonstrated successfully.
