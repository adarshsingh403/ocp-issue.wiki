Issue: kube-apiserver CO is stuck in degraded state.
Restart host-level services (on the node hosting the failing API pod):
SSH into that affected node and restart crio, kubelet & openvswitch
$ ssh core@<node-ip>
$ sudo systemctl restart openvswitch 
$ sudo systemctl restart crio
$ sudo systemctl restart kubelet
Recreate OVN pods
$ oc delete pod -n openshift-ovn-kuberenets <failing-pod>
Restart the failing kube-apiserver installer pods so it recreates and reclaims the port cleanly.
$ oc delete pod -n openshift-kube-apiserver <failing-api-pod>
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
Issue: Chrony.conf file misconfiguration:
on-disk validation fails on file content mismatch during MCO upgrade in OpenShift 4
https://access.redhat.com/solutions/5315421

Perform one by one on all nodes.

FILE_PATH=/etc/chrony.conf

NODE=node_namew2.abcd.local

CURRENTCONFIG=$(oc get nodes ${NODE} -o json | \
  jq -r '.metadata.annotations."machineconfiguration.openshift.io/currentConfig"')

oc get mc ${CURRENTCONFIG} -o json | \
  jq -r --arg file_path ${FILE_PATH} '.spec.config.storage.files[] | select(.path == $file_path) | .contents.source' | \
  cut -d',' -f1

oc debug node/${NODE} -- chroot /host bash -c "jq -r --arg file_path ${FILE_PATH} '.spec.config.storage.files[] | select(.path == \$file_path) | .contents.source' /etc/machine-config-daemon/currentconfig | cut -d',' -f2- | base64 -d > ${FILE_PATH}"

Validation:
oc get pods -n openshift-machine-config-operator -l k8s-app=machine-config-daemon -o wide | grep [node_name]
All pods should be running 
oc get co
oc get no


Lable worker node as Infra:

oc label node node_namew2.abcd.local node-role.kubernetes.io/infra=
oc label node node_namew2.abcd.local node-role.kubernetes.io=infra

kubectl label node node_namew2.abcd.local node-role.kubernetes.io/worker-


apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: infra
spec:
  machineConfigSelector:
    matchExpressions:
    - key: machineconfiguration.openshift.io/role
      operator: In
      values:
      - worker
      - infra
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/infra: ""
[user@hostname ~]$

Upload log to redhat using curl:

curl -k -u user_name \
-F "files[]=@must-gather.local.4064676922158241641.tar.gz" \
"https://access.redhat.com/hydra/rest/cases/043647437/attachments"

Pod logs collection script:

collect_pod_logs.sh

#!/bin/bash

# Get all pod names in the current namespace
pods=$(oc get pods -o jsonpath='{.items[*].metadata.name}')

# Iterate over each pod
for pod in $pods; do
  # Fetch logs for the pod and save to a text file named after the pod
  oc logs $pod > "${pod}.txt" 2>&1

  # Print status
  echo "Logs for $pod have been saved to ${pod}.txt"
done


SSH Issue:

The error you're seeing

Host key verification failed.
Offending ECDSA key in /root/.ssh/known_hosts:2
ECDSA host key for node_namew2.abcd.local has changed and you have requested strict checking.

To Fix This Safely:
You can remove the outdated host key entry from the known_hosts file:


cmd:ssh-keygen -R node_namew2.abcd.local

Then try connecting again:
ssh -i /root/.ssh/id_rsa core@node_namew2.abcd.local

Configuring an iSCSI initiator:
https://access.redhat.com/solutions/5170251
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
Collect old logs from Kibana:
https://access.redhat.com/solutions/4599791
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
To see the Audit logs:
Way1> oc adm node-logs <master-node-name> --path=kube-apiserver/audit.log
Way2> ssh core@<master-node>
sudo cat /var/log/kube-apiserver/audit.log
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
etcd backup steps and store at bastion node:
debug into the node then 
chroot /host
/usr/local/bin/cluster-backup.sh /home/core/etcd-backup-4_12
exit
cp -r /host/home/core/etcd-backup-4_12/ /tmp/
from other terminal
oc cp openshift-debug-qcrgc/node_namew2.abcd.local-debug:/tmp/etcd-backup-4_12 ./etcd-backup-4_12/
ls -l ./etcd-backup-4_12/
ssh into the node
then switch to the root user: sudo -I
/usr/local/bin/cluster-backup.sh /tmp/
chmod +x /tmp/static_kuberesources_2025-08-27_095703.tar.gz
chmod +x /tmp/snapshot_2025-08-27_095703.db
chown core:core /tmp/snapshot_2025-08-27_095703.db
chown core:core /tmp/static_kuberesources_2025-08-27_095703.tar.gz
from the bastion node:
[root@hostname .ssh]# scp -i id_rsa  core@10.157.278.110:/tmp/static_kuberesources_2025-08-27_095703.tar.gz .
static_kuberesources_2025-08-27_095703.tar.gz                                                                              100%   68KB  43.3MB/s   00:00
[root@@hostname .ssh]# scp -i id_rsa  core@10.157.278.110:/tmp/snapshot_2025-08-27_095703.db .
snapshot_2025-08-27_095703.db                                                                                              100%   68MB 198.3MB/s   00:00
[root@hostname .ssh]# 
[root@hostname .ssh]# ls -lrth
total 69M
-rw-------. 1 root root 1.2K May 26  2024 authorized_keys
-rw-r-----. 1 root root  739 Jul 22 10:13 id_rsa.pub
-rw-------. 1 root root 3.4K Jul 22 10:13 id_rsa
-rw-r-----. 1 root root   35 Jul 22 12:14 kubeadmin-details
-rw-r--r--. 1 root root 1.6K Aug 27 09:52 known_hosts
-rwx--x---. 1 root root  68K Aug 27 10:02 static_kuberesources_2025-08-27_095703.tar.gz
-rwx--x---. 1 root root  69M Aug 27 10:03 snapshot_2025-08-27_095703.db
[root@hostname .ssh]# pwd
/root/.ssh
[root@hostname .ssh]#
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
Auto completion
source <(oc completion bash)
echo 'source <(oc completion bash)' >> ~/.bashrc
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
How to add a user to htpasswd identity provider in openshift4:
1. Replace secret
  1-1. Confirm htpasswd secret name;
  # oc get secret -n openshift-config
  1-2. Dump username and password to htpasswd file;
  # oc extract secret/HTPASSWD_SECRET --to - -n openshift-config > htpasswd
  1-3. Add the entires to the htpasswd file;
  # htpasswd -B -b htpasswd USERNAME PASSWORD
  # cat htpasswd
  labuser:$xxxxxxxxxxxxxx
  USERNAME:ENCRIPTED_PASSWORD <==== new user entry is added
  1-4. Replace secret with new one, which is based on htpasswd file, on which the entries had been added at 1-3.;
  # oc create secret generic HTPASSWD_SECRET --from-file=htpasswd --dry-run -o yaml -n openshift-config | oc replace -f -
2. Check identity
  # oc get identity
3. oc adm policy add-cluster-role-to-user cluster-reader SNreader
oc adm policy add-role-to-user view acmocuatapp -n acmuat

4. Login into user

  # oc login -u USERNAME 
  # oc get users
---------------------------
To generate the token of current user
oc whoami -t
[user@hostname ~]$ oc whoami -t
sha256~WgfraJUdsijisjisshuNhjbhbssaLfPLcsjiiYg
[user@hostname ~]$ curl -k -H "Authorization: Bearer sha256~WgfraJUGN3sjsksjhuNhjbhbssaLfPLcsjiiYg"      https://api.dr.cfdbwsis.local:6443/api
{
  "kind": "APIVersions",
  "versions": [
    "v1"
  ],
  "serverAddressByClientCIDRs": [
    {
      "clientCIDR": "0.0.0.0/0",
      "serverAddress": "10.134.399.23:6443"
    }
  ]
}[user@hostname ~]$
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
tenable token generation:
oc create sa tenable-sa -n default
oc adm policy add-cluster-role-to-user cluster-reader system:serviceaccount:default:tenable-sa
oc auth can-i list nodes --as=system:serviceaccount:default:tenable-sa
oc auth can-i delete nodes --as=system:serviceaccount:default:tenable-sa
oc create token tenable-sa -n default --duration=8760h > new-tidrc-token-one-year.txt
oc create token snow-discovery -n openshift-monitoring --duration=8760h > SN-dr-token-one-year.txt
oc whoami --show-server
#Validation: 
curl -k -H "Authorization: Bearer $(cat new-drc-token-one-year.txt)" https://api.drc.cdfgs.local:6443/api

curl -k -H "Authorization: Bearer $(cat sn-dis.txt)" https://api.drc.cdfgs.local:6443/version

[user@hostname ~]$ LD_LIBRARY_PATH=/usr/lib64 curl -k -H "Authorization: Bearer $(cat uat-token-one-year.txt)" https://api.drc.cdfgs.local:6443/api
{
  "kind": "APIVersions",
  "versions": [
    "v1"
  ],
  "serverAddressByClientCIDRs": [
    {
      "clientCIDR": "0.0.0.0/0",
      "serverAddress": "10.144.132.995:6443"
    }
  ]
}[user@hostname ~]$
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
To renew self signed certificate:
https://access.redhat.com/solutions/6458661
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
To check the costume certificate configured or not (if out should be blank then not):
oc get ingresscontroller.operator default -n openshift-ingress-operator -o yaml | grep defaultCertificate
_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-_-
To check the cert date:
[user@hostname ~]$ oc get secret router-certs-default -o yaml -n openshift-ingress | grep crt | awk '{print $2}' | base64 -d | openssl x509 -noout -dates -issuer -subject
notBefore=Jun 17 08:31:10 2025 GMT
notAfter=Jun 17 08:31:11 2027 GMT
issuer=CN = ingress-operator@1686689509
subject=CN = *.apps.dr.ssji.local
[user@hostname ~]$ oc get secret router-ca -oyaml -n  openshift-ingress-operator |  grep crt | awk '{print $2}' | base64 -d | openssl x509 -noout -dates -issuer -subject
notBefore=Jun 13 20:51:48 2023 GMT
notAfter=Jun 12 20:51:49 2025 GMT
issuer=CN = ingress-operator@1686689509
subject=CN = ingress-operator@1686689509
[user@hostname ~]$



