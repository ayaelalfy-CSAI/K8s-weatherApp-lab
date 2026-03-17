1) in the Auth 
mysql
we create the secret and headless-service and job and statefulset

the secret: 
 kubectl create secret generic mysecret \
  --from-literal=root-password="rootpassword" \
  --from-literal=user-password="userpassword" \
  --from-literal=secret-key="secretkey"
secret/mysecret created

pvc-f85b8216-1ad0-4885-9efe-3244ba708c65
pvc-f85b8216-1ad0-4885-9efe-3244ba708c65
mysql-pvc-mystatefulset-0
