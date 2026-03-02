# k8s secrets

## Goal

Learn how `k8s secrets` work and test them out.

## Prerequisites

A `k8s` cluster.

## Introduction

We want to use `k8s secrets` to avoid putting them in the container configuration or in your application code. By default, anyone who has full access to the cluster can find out the values of the secrets, but there is configuration and other tools that can help you secure them.

## Creation

Let's start with some input, like for example an API key and a SSH key. If we want to store them in a file, we would usually put them in a JSON called *credentials.json* like this:
```sh
{
    "api_key": "my super secret APIKey !!!",
    "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
}
```
We can use `kubectl` to get it to generate the secret for us by calling:
```sh
kubectl create secret generic my-secret --from-file=credentials.json --dry-run=client -o yaml > secret.yaml
```
This generates a file called *secret.yaml* with the following content:
```yaml
apiVersion: v1
data:
  credentials.json: ewogICAgImFwaV9rZXkiOiAibXkgc3VwZXIgc2VjcmV0IEFQSUtleSAhISEiLAogICAgInNzaF9rZXkiOiAiQUNDREVGR0hJSktMTU5PUFFSU1RVVldYWVoiCn0K
kind: Secret
metadata:
  creationTimestamp: null
  name: my-secret
```
If we take a look at it, we notice that the content of the JSON was Base64 encrypted in the *data* field as a key-value pair, where *credentials.json* is the key.

But we can store the content in a different way. Let's create a second file named *secret2.yaml*. We can store the data of our file unmodified in the secret like this:
```yaml
apiVersion: v1
stringData:
  credentials.json: |
    {
        "api_key": "my super secret APIKey !!!",
        "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
    }
kind: Secret
metadata:
  creationTimestamp: null
  name: my-secret2
```
Well, it needs some indentation, but otherwise it is the exact content as our file.
But in our JSON we have 2 credentials, so another option is to store those 2 credentials in a `k8s secret`. We can do this a bit programatically like this:
```sh
echo "apiVersion: v1
kind: Secret
metadata:
  name: my-secret3
stringData:" > secret3.yaml

jq -r 'to_entries | .[] | "  \(.key): \(.value)"' credentials.json >> secret3.yaml
```
, which will generate:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-secret3
stringData:
  api_key: my super secret APIKey !!!
  ssh_key: ACCDEFGHIJKLMNOPQRSTUVWXYZ
```
Until now we saw *stringData* 2 times. So we use string data, when we want to have the content as it is. Let's create a 4th secret with our 2 credentials as *data*. We can run the following:
```sh
kubectl create secret generic my-secret4 \
  --from-literal=api_key='my super secret APIKey !!!' \
  --from-literal=ssh_key='ACCDEFGHIJKLMNOPQRSTUVWXYZ' \
  --dry-run=client -o yaml > secret4.yaml
```
, which will generate secret4.yaml with he following content:
```yaml
apiVersion: v1
data:
  api_key: bXkgc3VwZXIgc2VjcmV0IEFQSUtleSAhISE=
  ssh_key: QUNDREVGR0hJSktMTU5PUFFSU1RVVldYWVo=
kind: Secret
metadata:
  creationTimestamp: null
  name: my-secret4
```
The difference is that the values of the *api_key* and *ssh_key* keys are Base64 encoded.  While this works fine for the simple *api_key* value, it's important to understand that  in a real-world scenario, an SSH private key would look something like this:
```sh
-----BEGIN OPENSSH PRIVATE KEY-----
ABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDAB
...
ABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCDABCD
-----END OPENSSH PRIVATE KEY-----
```
When creating a secret from such a file, you wouldn't use *--from-literal* as we did in this example. Instead, you would use:
```sh
kubectl create secret generic my-ssh-secret --from-file=ssh_key=/path/to/private/key
```
This way, `k8s` handles the file content (including line breaks) properly, and the multi-line format is preserved when mounted in a pod. Our simple example with a single-line *ACCDEFGHIJKLMNOPQRSTUVWXYZ* is just for demonstration purposes.

Now we have 4 `k8s secrets` to play around with, 2 of them with the binary of our JSON file, and 2 of them with the values of our credentials.
Do note that the our secrets do not have a namespace, so they will land in the default namespace. Let's apply all of them in our cluster:
```sh
kubectl apply -f .
```
Let's make sure that they were successfully created by running:
```sh
kubectl get secrets -o wide
```
, which returns:
```sh
NAME         TYPE     DATA   AGE
my-secret    Opaque   1      46s
my-secret2   Opaque   1      46s
my-secret3   Opaque   2      46s
my-secret4   Opaque   2      46s
```
, so we're ready to start using them.

## Usage

To be able to use a `k8s secret` in a container, we need to create a volume mount that references the secret, and mount it in the container, or create an environment variable that holds the data of the secret.

Let's start by creating a deployment for *secret.yaml* and trying to access its data as volume mount:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-secret-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-secret-app
  template:
    metadata:
      labels:
        app: my-secret-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            cat /etc/secret-data/credentials.json
            sleep 3600
        volumeMounts:
        - name: my-secret-volume
          mountPath: /etc/secret-data
          readOnly: true
      volumes:
      - name: my-secret-volume
        secret:
          secretName: my-secret
```
, and apply it:
```sh
kubectl apply -f deployment-my-secret.yaml
```
Now we can find out what happened inside the container, so let's call:
```sh
kubectl logs deployment/my-secret-deployment
```
The output of this is:
```sh
{
    "api_key": "my super secret APIKey !!!",
    "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
}
```
, which looks good, because it is the content of our original file *credentials.json*.
But at first look you might ask yourself why we get the original file, since the secret named *my-secret* contains:
```yaml
data:
  credentials.json: ewogICAgImFwaV9rZXkiOiAibXkgc3VwZXIgc2VjcmV0IEFQSUtleSAhISEiLAogICAgInNzaF9rZXkiOiAiQUNDREVGR0hJSktMTU5PUFFSU1RVVldYWVoiCn0K
```
, where the content is Base64 encoded, so why was the output not the Base64 encoded value? The reason for it is because `k8s` does the work for us. Since we were forced to Base64 encode our data in the secret, it is only natural that `k8s` can infer this, and do the decoding job for us. This is why we see in the logs the decoded value, so the original content of our JSON credentials.

This method of loading file is especially useful when you expect your secret data as a file. But if you want, you can also put the secret data in an environment variable. When we load the secret data as this, we do not need the volume mount. Let's update our deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-secret-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-secret-app
  template:
    metadata:
      labels:
        app: my-secret-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "Secret content from volume mount as file:"
            cat /etc/secret-data/credentials.json
            echo "Secret content from CREDENTIALS environment variable:"
            echo "$CREDENTIALS"
            sleep 3600
        env:
        - name: CREDENTIALS
          valueFrom:
            secretKeyRef:
              name: my-secret
              key: credentials.json
        volumeMounts:
        - name: my-secret-volume
          mountPath: /etc/secret-data
          readOnly: true
      volumes:
      - name: my-secret-volume
        secret:
          secretName: my-secret
```
, and apply it:
```sh
kubectl apply -f deployment-my-secret.yaml
```
If we now read the logs again:
```sh
kubectl logs deployment/my-secret-deployment
```
, we get:
```sh
Secret content from volume mount as file:
{
    "api_key": "my super secret APIKey !!!",
    "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
}
Secret content from CREDENTIALS environment variable:
{
    "api_key": "my super secret APIKey !!!",
    "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
}
```
So the content is the same. For the CREDENTIALS environment variable `k8s` also automatically does the Base64 decoding for us.

Let's continue by creating a deployment for *secret2.yaml* and trying to access its data:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-secret2-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-secret2-app
  template:
    metadata:
      labels:
        app: my-secret2-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "Secret content from volume mount as file:"
            cat /etc/secret-data/credentials.json
            echo "Secret content from CREDENTIALS environment variable:"
            echo "$CREDENTIALS"
            sleep 3600
        env:
        - name: CREDENTIALS
          valueFrom:
            secretKeyRef:
              name: my-secret2
              key: credentials.json
        volumeMounts:
        - name: my-secret2-volume
          mountPath: /etc/secret-data
          readOnly: true
      volumes:
      - name: my-secret2-volume
        secret:
          secretName: my-secret2
```
, and apply it:
```sh
kubectl apply -f deployment-my-secret2.yaml
```
If we now read the logs:
```sh
kubectl logs deployment/my-secret2-deployment
```
, we get:
```sh
Secret content from volume mount as file:
{
    "api_key": "my super secret APIKey !!!",
    "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
}
Secret content from CREDENTIALS environment variable:
{
    "api_key": "my super secret APIKey !!!",
    "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
}
```
At this point this is nothing special, since there is no magical automatic Base64 decoding happening, since the secret data is provided as it is. Remember that we defined the data for the second secret as:
```yaml
stringData:
  credentials.json: |
    {
        "api_key": "my super secret APIKey !!!",
        "ssh_key": "ACCDEFGHIJKLMNOPQRSTUVWXYZ"
    }
```
so we got exactly this data.

Let's continue by creating a deployment for *secret3.yaml* and trying to access its data:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-secret3-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-secret3-app
  template:
    metadata:
      labels:
        app: my-secret3-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "Secret content from volume mount as file for api_key:"
            cat /etc/secret-data/api_key
            echo ""
            echo "Secret content from volume mount as file for ssh_key:"
            cat /etc/secret-data/ssh_key
            echo ""
            echo "Secret content from API_KEY environment variable:"
            echo "$API_KEY"
            echo "Secret content from SSH_KEY environment variable:"
            echo "$SSH_KEY"
            sleep 3600
        env:
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret3
              key: api_key
        - name: SSH_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret3
              key: ssh_key
        volumeMounts:
        - name: my-secret3-volume
          mountPath: /etc/secret-data
          readOnly: true
      volumes:
      - name: my-secret3-volume
        secret:
          secretName: my-secret3
```
Let's remember that in *secret3.yaml* we used two key-value pairs. When we mount this secret as a volume, `k8s` automatically creates files with the name of the keys and with content corresponding to the values of the keys. That is why we are printing the content of 2 files from the */etc/secret-data* mount location in the container.
Now we can now apply the deployment:
```sh
kubectl apply -f deployment-my-secret3.yaml
```
If we now read the logs:
```sh
kubectl logs deployment/my-secret3-deployment
```
, we get:
```sh
Secret content from volume mount as file for api_key:
my super secret APIKey !!!
Secret content from volume mount as file for ssh_key:
ACCDEFGHIJKLMNOPQRSTUVWXYZ
Secret content from API_KEY environment variable:
my super secret APIKey !!!
Secret content from SSH_KEY environment variable:
ACCDEFGHIJKLMNOPQRSTUVWXYZ
```
The content of the files that were mounted and environment variable looks good. Let's test the 4th secret by creating a similar deployment:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-secret4-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-secret4-app
  template:
    metadata:
      labels:
        app: my-secret4-app
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - |
            echo "Secret content from volume mount as file for api_key:"
            cat /etc/secret-data/api_key
            echo ""
            echo "Secret content from volume mount as file for ssh_key:"
            cat /etc/secret-data/ssh_key
            echo ""
            echo "Secret content from API_KEY environment variable:"
            echo "$API_KEY"
            echo "Secret content from SSH_KEY environment variable:"
            echo "$SSH_KEY"
            sleep 3600
        env:
        - name: API_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret4
              key: api_key
        - name: SSH_KEY
          valueFrom:
            secretKeyRef:
              name: my-secret4
              key: ssh_key
        volumeMounts:
        - name: my-secret4-volume
          mountPath: /etc/secret-data
          readOnly: true
      volumes:
      - name: my-secret4-volume
        secret:
          secretName: my-secret4
```
If you take a look at the deployment, there is no difference(except naming) compared to the previous one. The reason for this is because now we are pretty sure that `k8s` will automatically take care of the Base64 decoding, so let's apply the deployment:
```sh
kubectl apply -f deployment-my-secret4.yaml
```
If we now read the logs:
```sh
kubectl logs deployment/my-secret4-deployment
```
, we get:
```sh
Secret content from volume mount as file for api_key:
my super secret APIKey !!!
Secret content from volume mount as file for ssh_key:
ACCDEFGHIJKLMNOPQRSTUVWXYZ
Secret content from API_KEY environment variable:
my super secret APIKey !!!
Secret content from SSH_KEY environment variable:
ACCDEFGHIJKLMNOPQRSTUVWXYZ
```
The logs confirm our assumption and now we notice that everything looks good.

## Advanced section

First of all, let's not the usage of *readOnly: true* configuration for volume mounts. The reason for this is because we do not want some random pods to change our secrets.

Secrets update works a bit different, depending on usage:
- Volume mounts: If you update a secret, the mounted files in running pods are automatically updated (though it may take up to ~60 seconds due to the kubelet's periodic sync cache).
- Environment variables: These are not updated right away. If you update a secret, any running pods will continue using the old value until the pod is restarted.
This is an important distinction when deciding between volume mounts and environment variables for your use case.

`k8s secrets` also have a type. The default value is *Opaque*, which we saw in action. There are other types as well, like *kubernetes.io/basic-auth*, *kubernetes.io/ssh-auth*, *kubernetes.io/tls*, *bootstrap.kubernetes.io/token*, and others. So one question is, if *Opaque* type works so well, why use anything else? Let's try out another type first by creating a new secret:
```yaml
# secret5.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-tls-secret
type: kubernetes.io/tls
data:
  tls.crt: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tLQo=
  tls.key: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tLQo=
```
, and applying it:
```sh
kubectl apply -f secret5.yaml
```
This works, but it does not demonstrate anything, we expected it to work. Let's change the name of the keys:
```yaml
# secret5.yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-tls-secret
type: kubernetes.io/tls
data:
  aaa: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tLQo=
  bbb: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tLQo=
```
, and apply it again:
```sh
kubectl apply -f secret5.yaml
```
This command now fails with:
```sh
The Secret "my-tls-secret" is invalid:
* data[tls.crt]: Required value
* data[tls.key]: Required value
```
So this means that by specifying a type, `k8s` validates the secret and does not deploy it if it fails the validation. The advantage of this is first of all the usage intent declared by type, and reliability of existence of predefined keys, based on the type. This can allow other software to use the secrets for their dedicated purpose, based on its type.

## Cleanup

If you followed along, run the command to clean everything up:
```sh
kubectl delete -f .
```
