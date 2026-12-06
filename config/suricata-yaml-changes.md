# Changes made to /etc/suricata/suricata.yaml

|Setting|Value|Reason|
|-|-|-|
|vars.address-groups.HOME\_NET|"\[192.168.189.0/24]" (lab subnet)|Defines the protected network used by the rules|
|af-packet.interface|ens33 (replace with your interface)|Interface Suricata reads packets from|
|default-rule-path|/var/lib/suricata/rules|Where suricata-update stores rules|
|rule-files|suricata.rules and local.rules|Loads ET Open and the custom rules|
|eve-log|enabled (alert, http, dns, flow)|Structured JSON output for analysis|

## Not in the yaml file (re-run after every sensor reboot)

```
sudo ethtool -K ens33 gro off lro off
```

## Validation

```
sudo suricata -T -c /etc/suricata/suricata.yaml -v
sudo systemctl restart suricata
sudo systemctl status suricata
```

