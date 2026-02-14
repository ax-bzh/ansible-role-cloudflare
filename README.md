# Ansible Role: Cloudflare

Manage Cloudflare DNS A records via API with full validation support.

## Description

This role provides DNS A record management for domains hosted on Cloudflare:

- **Create** new DNS A records
- **Update** existing records when IP changes
- **Delete** records when no longer needed
- **Proxy control** to enable/disable Cloudflare proxy
- **TTL management** with configurable time-to-live
- **Input validation** with regex patterns for all parameters

## Requirements

### Prerequisites

- Cloudflare account with API access
- Domain already configured in Cloudflare
- Ansible collection `community.general`

```bash
ansible-galaxy collection install community.general
```

## Role Variables

### Required Variables

| Variable | Description |
|----------|-------------|
| `cloudflare_token` | Cloudflare API token with DNS edit permissions |
| `cloudflare_domain` | Domain/zone to manage (e.g., `example.com`) |
| `records` | List of DNS records to manage |

### Optional Variables

| Variable | Description |
|----------|-------------|
| `cloudflare_account_email` | Cloudflare account email (for validation) |

### Record Structure

Each record in the `records` list must have:

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | FQDN for the A record (e.g., `sub.example.com`) |
| `target_ipv4` | Yes | IPv4 address to point to |
| `state` | Yes | `present` or `absent` |
| `ttl` | No | Time to live (120-2147483647 seconds, or 1 for auto) |
| `solo` | No | Remove other records with same name (default: `true`) |
| `proxied` | No | Enable Cloudflare proxy (default: `true`) |
| `comment` | No | Optional comment for the record |

## Dependencies

### Ansible Collections

```yaml
# requirements.yml
collections:
  - name: community.general
```

## Example Playbook

### Basic Usage

```yaml
---
- name: Manage Cloudflare DNS
  hosts: localhost
  gather_facts: false
  vars:
    cloudflare_token: "{{ vault_cloudflare_token }}"
    cloudflare_domain: "example.com"
    records:
      - name: "www.example.com"
        target_ipv4: "192.0.2.1"
        state: present
        proxied: true

      - name: "api.example.com"
        target_ipv4: "192.0.2.2"
        state: present
        proxied: false
        ttl: 300

  tasks:
    - name: Manage DNS A records
      ansible.builtin.include_role:
        name: ax-bzh.cloudflare
        tasks_from: a_record.yml
```

### Multiple Records with Different States

```yaml
---
- name: Update DNS records
  hosts: localhost
  gather_facts: false
  vars:
    cloudflare_token: "{{ vault_cloudflare_token }}"
    cloudflare_domain: "example.com"
    records:
      # Create new record
      - name: "new-service.example.com"
        target_ipv4: "192.0.2.10"
        state: present
        proxied: true
        comment: "New service endpoint"

      # Update existing record
      - name: "existing.example.com"
        target_ipv4: "192.0.2.20"
        state: present
        ttl: 600

      # Delete old record
      - name: "old-service.example.com"
        target_ipv4: "192.0.2.30"
        state: absent

  tasks:
    - name: Manage DNS A records
      ansible.builtin.include_role:
        name: ax-bzh.cloudflare
        tasks_from: a_record.yml
```

## Role Structure

```
cloudflare/
├── tasks/
│   └── a_record.yml      # DNS A record management
├── meta/
│   └── main.yml          # Galaxy metadata
├── .ansible-lint         # ansible-lint configuration
├── .yamllint             # yamllint configuration
├── CHANGELOG.md          # Changelog
├── LICENSE               # MIT License
└── README.md             # Documentation
```

## Task Files

| Task File | Description |
|-----------|-------------|
| `a_record.yml` | Create, update, or delete DNS A records |

## Validation

The role validates all inputs before making API calls:

- **cloudflare_token**: Must be defined
- **cloudflare_domain**: Must match domain regex pattern
- **records**: Must be a non-empty list
- **records[].name**: Must be a valid FQDN (4-63 characters)
- **records[].target_ipv4**: Must be a valid IPv4 address
- **records[].ttl**: Must be between 120-2147483647 (or 1 for auto)

## License

MIT

## Author

- **ax-bzh** - *Maintainer*

## Links

- [Cloudflare API Documentation](https://developers.cloudflare.com/api/)
- [community.general.cloudflare_dns Module](https://docs.ansible.com/ansible/latest/collections/community/general/cloudflare_dns_module.html)
