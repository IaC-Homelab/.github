# 🏠 IaC-Homelab

**Goal:** A highly automated and secure homelab environment. This organization serves as the single source of truth for provisioning, configuration, and workload orchestration using Infrastructure as Code (IaC).

> [!TIP]  
> 🆕 Check out the project board: **[Task Board 📋](https://github.com/users/pukar10/projects/1)** (DEPRECATED)

## Hardware

### Networking

- **Router**: Protecli Vault FW48
  - NICs: 4x 1GbE
  - OS: OPNsense
  - Role: Gateway, DHCP, Unbound, VLAN routing
- **Switch**: Cisco CBS350
  - Ports: 10x 1GbE
  - Role: PoE, VLAN, port expansion
- **Access Point**: UniFi U7 Pro
  - Role: WLAN

### Compute

1. **Optiplex 7021**:
    - CPU: Intel Core i7-4790 (Haswell, 4th Gen)
    - vCPUs: 8 (4 physical, 2 threads per)
    - Socket(s): 1
    - iGPU: Intel HD Graphics 4600
    - RAM: 32GB
    - Storage: SSD 256GB (~151 GiB available)
2. **Optiplex 7021**:
    - vCPU: 8
    - RAM: 32GB
    - Storage: SSD 800GB (~597 GiB available)
3. **Optiplex 7021**:
    - vCPU: 8
    - RAM: 32GB
    - Storage: SSD 256GB (~141 GiB available)


## Infra Stack

- Hypervisor: Proxmox
- Provisioning: Terraform, Pulumi
- Configuration: Ansible
- Orchestration: Kubernetes

