Welcome to the redinfra wiki!


# Initial configuration

## AWS AMI config

AWS AMI ID that you wish to use to create AWS EC2 VMs are referenced in the config/aws.yml file
```
---
eu-west-1: ami-03fd334507439f4d1
eu-west-2: ami-091f18e98bc129c4e
eu-west-3: ami-06e02ae7bdac6b938
eu-central-1: ami-07eef52105e8a2059
eu-north-1: ami-09a9858973b288bdd
us-east-1: ami-04b4f1a9cf54c11d0
us-east-2: ami-0cb91c7de36eed2cb
us-west-1: ami-07d2649d67dbe8900
us-west-2: ami-00c257e12d6828491
```

## API keys

API keys for multiple services will be defined in the config/mail.yml file
Tags will be automatically added in the AWS items
```
---
api:
  aws_key: <AWS KEY>
  aws_secret: <AWS SECRET>
  cloudflare_key: <CLOUDFLARE KEY>
  sendgrid_api: <SENDGRID KEY>
  o365:
    - tenant_id: <TENANT_UUID>
      client_id: <CLIENT_UUID>
      client_secret: <CLIENT_SECRET>
tags:
  Team: RedTeam
  Owner: Test
routing:
  vpn_interface: tap0
  iptables_chain: redinfra
  vpn_range: 192.168.40.0/24
  rule_start_table: 10
  rule_priority: 30000
vpn:
  region: eu-west-1
  instance_type: t2.micro
```

# Mission configuration

## Base config

Config file for a single mission

```
---
mission: mission-name
enabled: true
name1:
   [...]
name2:
   [...]
```

## AWS server to internal server config

This config creates an EC2 instance in the region you choose and links it to the internal server of your choice.
 * region: AWS region (must be defined in config/aws.yml)
 * instance_type: AWS instance created, t2.micro is usually enough
 * ports: Ports that will be redirected to the local instance
 * dns_proxy: list of domains (zone must be registered in Cloudflare), domains  in this list will have Cloudflare as a front
 * local_ip: IP of the internal server where the AWS instance connections will be redirected to
```
payloads:
  region: eu-west-3
  instance_type: t2.micro
  ports:
    - 80
    - 443
  dns_proxy:
    - payloads.redteam.link
  local_ip: 192.168.56.161
```

## Web server

```
---
c2:
  region: eu-west-3
  instance_type: t2.micro
  ports:
    - 80
    - 443
  dns_proxy:
    - www.redteamdomain.com
  local_ip: 192.168.56.101
  ansible:
    - playbook: install_web.yml
      args:
        web_domains:
          - site: www.redteamdomain.com
            locations: 
              - location: /payloads/
                fallback_path: /
                allow:
                  country:
                    - ES
                  ASN: []
                disallow:
                  country: []
                  ASN:
                    - Microsoft
                    - AWS
                    - Google
              - location: /c2/
                proxy: http://127.0.0.1:82
```

## Standalone mail server (with SendGrid)

This config creates an standalone mail server
 * dns_A: list of domains (zone must be registered in Cloudflare), domains in this list won't have Cloudflare as a front
 * dns: Register other DNS entries (zone must be registered in Cloudflare)
 * mail: Mail that will be registered as a Sendgrid sender
 * ansible: Playbook used to create a standalone mail server and a gophish instance on the local server
```
phishing:
  region: eu-west-2
  instance_type: t2.micro
  ports: 
    - 25
    - 80
    - 443
    - 587
  dns_A:
    - mx.redteamdomain.com
  dns_proxy:
    - test2.redteamdomain.com
  dns:
    MX:
      - key: redteamdomain.com
        value: mx.redteamdomain.com
  mail:
    - mail: john.doe@redteamdomain.com
      name: John Doe
  local_ip: 192.168.56.100
  ansible: 
    - playbook: install_mail.yml
      args:
        domains:
          - domain: redteamdomain.com
            users:
              - name: John Doe
                mail: john.doe
                password: admin
        sendgrid_password: SENDGRID_API 
    - playbook: install_gophish.yml
      args:
        mails:
          - john.doe@redteamdomain.com
        web_domains:
          - test2.redteamdomain.com
        gophish_rid: token
        gophish_track_uri: /product
        gophish_uris:
          - /login
```


## C2 Server - Mythic

This config creates a Mythic C2
 * ansible: Playbook used to create a Mythic C2 instance with specific containers (local Containers must be in the files/ folder)

```
---
c2:
  region: eu-west-3
  instance_type: t2.micro
  ports:
    - 80
    - 443
  dns_proxy:
    - c2.redteamdomain.com
  local_ip: 192.168.56.101
  ansible:
    - playbook: install_mythic.yml
      args:
        mythic_password: Passw0rd!
        github_extensions:
          - https://github.com/MythicC2Profiles/httpx
          - https://github.com/MythicC2Profiles/smb
          - https://github.com/MythicC2Profiles/tcp
        local_extensions:
          - CustomContainer 
```

## WebDAV server

This config exposes a WebDAV server on the internet, can be useful for specific payloads
```
webdav:
  region: eu-west-3
  instance_type: t2.micro
  ports:
    - 80
    - 443
  dns_A:
    - webdav.domain.com
  local_ip: 192.168.1.53
  ansible:
    - playbook: install_webdav.yml
      args:
        web_domains:
          - site: webdav.domain.com
            letsencrypt: true
            letsencrypt_email: "admin@domain.com"
            backend_name: webdav
            fallback_path: https://google.com/
            allow:
              country:
                - ES
              ASN: []
            disallow:
              country: []
              ASN: []
```

## Responder server

This config exposes a Responder on the internet, can be useful for specific payloads
```
responder:
  region: eu-north-1
  instance_type: t3.micro
  ports:
    - 80
    - 445
  dns_A:
    - smb.redteamdomain.com
  local_ip: 192.168.56.102
  ansible:
    - playbook: install_responder.yml
```

## O365

This config performs the following in a O365 tenant
 * Creates and validates a domain (the zone must be defined in Cloudflare)
 * Adds services to the domain
 * Creates the user in the tenant
 * Adds a licence to the user if any is available
The following must be done manually (O365 API sucks)
 * Creating the tenant
 * Finish the DNS entries validation (also creates the DKIM keys for the domain)
 * Buy and revoke licences
Information to connect to the Tenant must be defined in config/mail.yml
```
phishing:
  o365:
    tenant_id: <TENANT_UUID>
    domains:
      - domain: redteamdomain.com
        services:
          - Email
          - OfficeCommunicationsOnline
        emails:
          - name: "John Doe"
            email: john@redteamdomain.com
            password: Passw0rd!
            usageLocation: US
```

## RedELK redirs.tgz install

This config installs the redirs.tgz on the destination server to send logs to RedELK
```
[... web server config ...]
    - playbook: install_redelk_redirectors.yml
      args:
        redirector_tgz: redirs.tgz 
        filebeatid: c2
        scenario_name: test_scenario
        redelk_url: 192.168.1.52:5044
```

## RedELK c2servers.tgz install

This config installs the c2servers.tgz on the destination server to send logs to RedELK
```
[... c2 server config ...]
    - playbook: install_redelk_c2.yml
      args:
        c2_tgz: c2servers.tgz 
        filebeatid: c2
        scenario_name: test_scenario
        redelk_url: 192.168.1.52:5044
```



# Adding a template

TODO