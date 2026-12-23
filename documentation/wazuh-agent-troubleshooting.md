

## SYMPTOM 
Wazuh does not recognize machine IP when creating a new agent for the VM. "Manager will refuse this address". Creating an enrollment token
for an address fails because address isn't in the certificate SAN.
## CAUSE 
Certificates were created at the time of installation and the VM didn't have it's second lab NIC.

Wazuh 

## Troubleshooting.
1. First check the IP addresses 
/var/wazuh-manager/bin/wazuh-manager-authd

Set the ip address in the following
WAZUH_MANAGER_REMOTED_CERT_SANS=IP:<ADDRESS> in /etc/wazuh-manager/local.env

## NOTE
In the recent 5.0.0 patch use --address.



"sudo openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
sudo cp -a /etc/wazuh-manager/certs /root/wazuh-manager-certs.before-san"

then stop the manager, sudo systemctl stop wazuh-manager

## Set the Address list

sudo sed -i '/^WAZUH_MANAGER_REMOTED_CERT_SANS=/d' /etc/wazuh-manager/local.env
echo 'WAZUH_MANAGER_REMOTED_CERT_SANS=DNS:HOST_NAME,IP:SERVER_IP,IP:MACHINE_IP' | sudo tee -a /etc/wazuh-manager/local.env

## Update permissions

sudo chown root:root /etc/wazuh-manager/local.env
sudo chmod 600 /etc/wazuh-manager/local.env

## Reissue certificate

sudo rm -f /etc/wazuh-manager/certs/remoted.pem /etc/wazuh-manager/certs/remoted-key.pem
sudo /var/wazuh-manager/bin/wazuh-manager-resolve-credentials --install
sudo /var/wazuh-manager/bin/wazuh-manager-certs stamp

## Verify 
sudo openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
