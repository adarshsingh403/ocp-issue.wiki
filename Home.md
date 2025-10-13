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

