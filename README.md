# Detection-Script

#!/bin/bash

NAMESPACE="demo-ns"
LOG_FILE="/home/ec2-user/auto-heal.log"

echo "Checking cluster at $(date)" >> $LOG_FILE

# Detect problematic pods
PROBLEM_PODS=$(kubectl get pods -n $NAMESPACE --no-headers | \
grep -E 'CrashLoopBackOff|ImagePullBackOff' | awk '{print $1}')

if [ -z "$PROBLEM_PODS" ]; then
    echo "No issues found" >> $LOG_FILE
    exit 0
fi

for POD in $PROBLEM_PODS
do
    echo "Problem detected in pod: $POD" >> $LOG_FILE

    # Get deployment name
    DEPLOYMENT=$(kubectl get pod $POD -n $NAMESPACE -o jsonpath='{.metadata.ownerReferences[0].name}')

    echo "Deployment: $DEPLOYMENT" >> $LOG_FILE

    # Send Email
    echo "Pod $POD is in bad state in $NAMESPACE" | mail -s "K8s Alert" prabhavatiagre@gmail.com

    # Send WhatsApp (using curl API example)
    curl -X POST https://api.whatsapp.com/send \
         -d "Pod $POD failed in $NAMESPACE"

    # Increase CPU & Memory (Advanced Auto Scale)
    kubectl patch deployment $DEPLOYMENT -n $NAMESPACE \
    --type='json' \
    -p='[
        {"op":"replace","path":"/spec/template/spec/containers/0/resources/limits/memory","value":"512Mi"},
        {"op":"replace","path":"/spec/template/spec/containers/0/resources/limits/cpu","value":"500m"}
    ]'

    # Rolling restart (zero downtime if replicas >1)
    kubectl rollout restart deployment $DEPLOYMENT -n $NAMESPACE

    echo "Auto-heal triggered for $DEPLOYMENT" >> $LOG_FILE

done

replicas: 3

strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1

CURRENT_MEM=$(kubectl get deployment $DEPLOYMENT -n $NAMESPACE \
-o jsonpath='{.spec.template.spec.containers[0].resources.limits.memory}')

echo "Current memory: $CURRENT_MEM" >> $LOG_FILE

