# Wazuh Agent Enrollment: Address not in certificate options

**Date:** 22/12/2026

## SYMPTOM 
Wazuh does not recognize machine IP when creating a new agent for the VM. "Manager will refuse this address". Creating an enrollment token
for an address fails because address isn't in the certificate SAN.
## CAUSE 
Certificates were created at the time of installation (/etc/wazuh-manager/certs/remoted.pem)and the VM didn't have it's second lab NIC.

## Troubleshooting.
1. First check the IP addresses 
  /var/wazuh-manager/bin/wazuh-manager-authd

2. Set the ip address in the following
  WAZUH_MANAGER_REMOTED_CERT_SANS=IP:<ADDRESS> in /etc/wazuh-manager/local.env

3. Back up the certifications
  "sudo openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName
sudo cp -a /etc/wazuh-manager/certs /root/wazuh-manager-certs.before-san"
  then stop the manager, sudo systemctl stop wazuh-manager

4. Set the full address list. Include every adress agent
sudo sed -i '/^WAZUH_MANAGER_REMOTED_CERT_SANS=/d' /etc/wazuh-manager/local.env
echo 'WAZUH_MANAGER_REMOTED_CERT_SANS=DNS:HOST_NAME,IP:SERVER_IP,IP:MACHINE_IP' | sudo tee -a /etc/wazuh-manager/local.env

5. Update permissions to lock down the file. (Manager does not start with unsafe .env files)

sudo chown root:root /etc/wazuh-manager/local.env
sudo chmod 600 /etc/wazuh-manager/local.env

5. Reissue certificate
sudo rm -f /etc/wazuh-manager/certs/remoted.pem /etc/wazuh-manager/certs/remoted-key.pem
sudo /var/wazuh-manager/bin/wazuh-manager-resolve-credentials --install
sudo /var/wazuh-manager/bin/wazuh-manager-certs stamp

6. Verify 
sudo openssl x509 -in /etc/wazuh-manager/certs/remoted.pem -noout -ext subjectAltName

7. Return to dashboard and create the agent.

## Notes
- `wazuh-manager-authd --list-credentials` does not exist in 5.0.0.
  Use openssl to list the SANs.
- Source: Wazuh docs, "Adding an address to the Wazuh manager certificate"
  (migration guide).
