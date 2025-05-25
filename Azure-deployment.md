# amcloud-platform Azure Deployment Guide

This guide documents the process for deploying the `amcloud-platform` microservices stack on Azure using Docker Compose, Azure Key Vault, and best practices for security and service exposure.

---

## Prerequisites

- An Azure account with permissions to manage VMs, Key Vault, and Networking.
- A Linux VM (Ubuntu recommended) with Docker and Docker Compose installed.
- Access to Azure Key Vault containing your environment secrets.
- The repository branch **`deploy_on_azure`** (or the branch containing azure folder).

---

## 1. Clone the Repository

```bash
git clone https://github.com/Project-In3-Uds/amcloud-platform.git
cd amcloud-platform
git checkout azure-deploy
```

---

## 2. Prepare Environment Variables from Azure Key Vault

The script `fetch-envs-from-keyvault.sh` will:
- Fetch the required environment secrets for all services from Azure Key Vault.
- Fix formatting to ensure compatibility with Docker Compose and your applications.
- Output one `.env.[service]` file per service in the `./env` directory.

**Usage:**
```bash
chmod +x fetch-envs-from-keyvault.sh
./fetch-envs-from-keyvault.sh
```

---


## 3. Deploy the Stack

All necessary configuration for mounting `.env` files and using `wait-for` is already included in the `docker-compose.yml` on the **`deploy_on_azure`** branch.

Start the stack with:

```bash
docker-compose up -d
```

---

## 5. Open Public Access to Gateway Service

**Only open port 8080 (the gateway service) to the public. All other services should remain internal.**

### Azure Portal Steps

- Go to your VM's "Networking" settings.
- Add an **inbound port rule** for TCP port `8080`.
- Set source to your public IP or to `Any` (less secure, but works for testing).
- All other service ports (e.g., 8888, 8081, 8082, etc.) should *not* be exposed in Azure’s firewall rules.

---

 
---

## 7. Test Service Availability

 

## Troubleshooting

- **Cannot connect from outside:** Double-check Azure firewall rules and that the application is listening on `0.0.0.0`.
- **Services exit after startup:** Inspect logs with `docker-compose logs <service>`.
- **Environment variable issues:** Ensure `.env.[service]` files are correctly formatted; rerun the fetch script if needed.

---

## Security Notes

- Never expose other service ports (besides gateway/8080) to the public internet.
- Use managed identities/service principals for production secrets access.
- Regularly rotate secrets in Azure Key Vault.

---

## References

- [Azure Key Vault Documentation](https://docs.microsoft.com/en-us/azure/key-vault/)
- [wait-for GitHub](https://github.com/eficode/wait-for)
- [Docker Compose](https://docs.docker.com/compose/)
