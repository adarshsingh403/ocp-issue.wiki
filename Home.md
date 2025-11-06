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



Issue: Chrony.conf file misconfiguration:
on-disk validation fails on file content mismatch during MCO upgrade in OpenShift 4
https://access.redhat.com/solutions/5315421

Perform one by one on all nodes.

FILE_PATH=/etc/chrony.conf

NODE=tsbahvskplusgoldw2.arabbanking.local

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

oc label node tsbahvskplusgoldin1.arabbanking.local node-role.kubernetes.io/infra=
oc label node tsbahvskplusgoldin1.arabbanking.local node-role.kubernetes.io=infra

kubectl label node tsbahvskplusgoldin1.arabbanking.local node-role.kubernetes.io/worker-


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
[kplus@tsbahvskpftobuat ~]$

Upload log to redhat using curl:

curl -k -u adarsh.singh86 \
-F "files[]=@must-gather.local.4064676922158241641.tar.gz" \
"https://access.redhat.com/hydra/rest/cases/04299579/attachments"


