# Prerequisite
* Follow this [prerequisite](https://github.com/timowang1991/cloud-pub-sub-tutorial/wiki/How-to-run#prerequisite)

* Create a push subscription with service account associated. See [official document](https://cloud.google.com/run/docs/triggering/pubsub-push#create-push-subscription)
<br/>![image](https://user-images.githubusercontent.com/5511042/160539109-74b4831d-9fb4-4915-be81-b424b85b5227.png)

# Run

* set env
```
export PROJECT_ID=<project_id>
```


* build
```
docker buildx build . --platform linux/amd64 -t pub-sub-run-test -f Dockerfile
docker tag pub-sub-run-test gcr.io/${PROJECT_ID}/pub-sub-run-test
docker push gcr.io/${PROJECT_ID}/pub-sub-run-test
```

* deploy
```
gcloud run deploy pub-sub-run-test --image gcr.io/${PROJECT_ID}/pub-sub-run-test --region asia-east1
```

* bind cloud run with service account
```
gcloud run services add-iam-policy-binding pub-sub-run-test \
   --member=serviceAccount:pub-sub-test@${PROJECT_ID}.iam.gserviceaccount.com \
   --role=roles/run.invoker \
   --region asia-east1
```

* see logs of your cloud run after you publish a message to your topic