# ipi-installation-vcenter
Configure a local dns
```bash
sudo dnf install -y dnsmasq
sudo systemctl enable --now dnsmasq
sudo vim /etc/dnsmasq.d/ocp.conf
```
Add below in file
```bash

domain=lab.local
server=8.8.8.8
server=1.1.1.1

address=/api.ocp.lab.local/10.0.0.11
address=/api-int.ocp.lab.local/10.0.0.11
address=/.apps.ocp.lab.local/10.0.0.12

# address=/master-0.ocp.lab.local/10.0.0.13
# address=/master-1.ocp.lab.local/10.0.0.14
# address=/master-2.ocp.lab.local/10.0.0.15
# address=/worker-0.ocp.lab.local/10.0.0.16
```
Add following line as per your interface in /etc/dnsmasq.conf file.
```bash
interface=ens160
```
Start the dnsmasq
```bash
systemctl enable dnsmasq --now
```
Add DNS IP entry in /etc/resolv.conf
```bash
nameserver 10.0.0.20
```
Check dig and verify if it returns the correct API and Ingress IP.

```bash
dig api.ocp.lab.local +short
dig api-int.ocp.lab.local +short
dig console-openshift-console.apps.ocp.lab.local +short
```
Download the OCP installer
```bash
# Get OpenShift installer and CLI for vSphere
curl -O https://mirror.openshift.com/pub/openshift-v4/clients/ocp/latest/openshift-install-linux.tar.gz
curl -O https://mirror.openshift.com/pub/openshift-v4/clients/ocp/latest/openshift-client-linux.tar.gz

tar -xzf openshift-install-linux.tar.gz
tar -xzf openshift-client-linux.tar.gz
sudo mv oc kubectl openshift-install /usr/local/bin/
```
Download vcenter certificates
```bash
wget --no-check-certificate https://vcenter.example.com/certs/download.zip
unzip download.zip
cp certs/lin/* /etc/pki/ca-trust/source/anchors/
update-ca-trust extract
```
Create a new install-config
```bash
openshift-install create install-config --dir=ocp-install
```
After creating the install-config run below command.
```bash
openshift-install create cluster --dir=ocp-install --log-level=info
```
