# NewVNet
# Lab 02: Secure 2-Tier Web Application Network on Azure

Build an Infrastructure as a Service (IaaS) architecture with a public web tier and a private database tier, separated by subnets and controlled with Network Security Groups (NSGs).

**Skills demonstrated:** virtual network design, network segmentation, NSG rules, Linux VM deployment, SSH key authentication, jump-host access, and connectivity testing with Azure Network Watcher.

> The database VM **represents** the data tier. No database or web application software is installed in the base lab.

**Source:** based on [name of the lab guide or course, with link]. **My additions:** [for example: the jump-host access steps, the explicit deny rule, and IP flow verify testing with screenshots].

## Architecture

```mermaid
flowchart LR
    Admin["Administrator / Internet"]

    subgraph RG["Resource group: rg-lab02-KimM (East US)"]
        subgraph VNet["vnet-lab02: 10.0.0.0/16"]
            subgraph Web["snet-web: 10.0.1.0/24 (public tier)"]
                W["vm-web-01<br/>Public + private IP"]
            end
            subgraph DB["snet-db: 10.0.2.0/24 (private tier)"]
                D["vm-db-01<br/>Private IP only: 10.0.2.4"]
            end
        end
    end

    Admin -- "SSH 22 (my IP only), HTTP 80" --> W
    W -- "Allow-Web-Subnet (priority 100)" --> D
    Admin -. "No direct path (no public IP)" .-x D
```

*Figure: Traffic reaches the database VM only through the web subnet. NSG rules on the database VM allow the web subnet and deny all other virtual network traffic.*

## Prerequisites

- An active Azure subscription
- A terminal with an SSH client (OpenSSH is built into Windows 10/11, macOS, and Linux)

## Lab variables

| Resource | Value |
|---|---|
| Resource group | `rg-lab02-KimM` |
| Region | East US |
| Virtual network | `vnet-lab02` (`10.0.0.0/16`) |
| Web subnet | `snet-web` (`10.0.1.0/24`) |
| Database subnet | `snet-db` (`10.0.2.0/24`) |
| Web VM | `vm-web-01` |
| Database VM | `vm-db-01` |
| VM size | `Standard_B1s` |
| Image | Ubuntu Server [version you used] LTS |

The original lab guide specifies Ubuntu 20.04 LTS, which is past standard support, so I used a currently supported LTS release.

## Deployment steps

### 1. Create the network

1. Search for **Virtual networks** and select **Create**.
2. Create the resource group `rg-lab02-KimM`, name the network `vnet-lab02`, and select **East US**.
3. Set the address space to `10.0.0.0/16`.
4. Add `snet-web` (`10.0.1.0/24`) and `snet-db` (`10.0.2.0/24`).
5. Select **Review + create**, then **Create**.

<img width="960" height="504" alt="Azure portal showing the virtual network configuration passing validation" src="https://github.com/user-attachments/assets/708d09ac-7fc1-43e6-8a41-2c349027b042" />

*Figure 1: Virtual network configuration passes validation.*

<img width="960" height="504" alt="Azure portal showing the virtual network deployment" src="https://github.com/user-attachments/assets/88dae728-a1c2-4da4-9a5f-cecbe3ca6198" />

*Figure 2: Virtual network deployment.*

✅ **Check:** both subnets are listed in the virtual network.

### 2. Deploy the web server

1. Search for **Virtual machines** and create a VM.
2. Set the name to `vm-web-01`, with the resource group, region, image, and size above.
3. Choose SSH public key authentication, username `azureuser`, and a new key pair named `key-lab02`.
4. Allow inbound **HTTP (80)** and **SSH (22)**.
5. On **Networking**, select `vnet-lab02` and `snet-web`, and create a Standard public IP.
6. Create the VM and download the private key.

<img width="960" height="504" alt="Azure portal creating the web server VM" src="https://github.com/user-attachments/assets/c884f500-0220-44a0-9f20-f096d77666d4" />

*Figure 3: Creating `vm-web-01`.*

<img width="960" height="504" alt="Azure portal showing the web server VM deployment complete" src="https://github.com/user-attachments/assets/33859ba2-c415-433e-b62f-3a6dcddcfc07" />

*Figure 4: `vm-web-01` deployment complete.*

✅ **Check:** the VM is running and has a public IP.

**Harden SSH:** in the web VM's NSG, change the SSH rule's source from **Any** to **My IP address**.

### 3. Deploy the database server

1. Create a second VM named `vm-db-01` with the same resource group, region, image, and size.
2. Use the existing `key-lab02` key.
3. On **Networking**, select `vnet-lab02` and **`snet-db`**.
4. Set **Public IP** to **None**, then create the VM.

<img width="960" height="504" alt="Azure portal creating the database VM in the database subnet with no public IP" src="https://github.com/user-attachments/assets/2a5bddac-a66f-4fc2-bc3e-01eab46f9035" />

*Figure 5: Creating `vm-db-01` in `snet-db`.*

<img width="960" height="504" alt="Azure portal showing the database VM deployment complete" src="https://github.com/user-attachments/assets/214a7aa6-d4fb-4e26-ae0a-045b21f318ea" />

*Figure 6: `vm-db-01` deployment complete.*

✅ **Check:** the VM has a private IP (expected `10.0.2.4`) and no public IP.

### 4. Test connectivity through the web server

Restrict the key's permissions first:

- Linux, macOS, or WSL: `chmod 400 ~/.ssh/key-lab02.pem`
- Windows PowerShell:
  ```powershell
  icacls $env:USERPROFILE\.ssh\key-lab02.pem /inheritance:r /grant:r "$($env:USERNAME):(R)"
  ```

Then connect to the web server:

```bash
ssh -i ~/.ssh/key-lab02.pem azureuser@<web-vm-public-ip>
```

<img width="960" height="504" alt="Terminal showing an SSH session to the web server" src="https://github.com/user-attachments/assets/c0062769-8f2e-460d-823b-9bcce14d4e82" />

*Figure 7: SSH session to `vm-web-01` (public IP redacted).*

From inside `vm-web-01`:

```bash
ping -c 4 10.0.2.4
```

<img width="960" height="504" alt="Terminal showing four ping replies from the database VM" src="https://github.com/user-attachments/assets/df855627-c587-4de0-93bb-04506e19bbb8" />

*Figure 8: Ping replies from `vm-db-01` (`10.0.2.4`).*

✅ **Check:** four replies are received.

### 5. Connect to the database server through the jump host

`vm-db-01` has no public IP, so you reach it by hopping through `vm-web-01`. Your private key stays on your computer and is never copied to the web server.

1. Open (or create) `~/.ssh/config` and add:

   ```text
   Host vm-web-01
       HostName <web-vm-public-ip>
       User azureuser
       IdentityFile ~/.ssh/key-lab02.pem

   Host vm-db-01
       HostName 10.0.2.4
       User azureuser
       IdentityFile ~/.ssh/key-lab02.pem
       ProxyJump vm-web-01
   ```

2. Connect to the database server:

   ```bash
   ssh vm-db-01
   ```

   Type `yes` at each host fingerprint prompt.
3. Confirm where you are:

   ```bash
   hostname
   hostname -I
   ```

✅ **Check:** the output shows `vm-db-01` and `10.0.2.4`, and you connected without a public IP on the database VM.

![Terminal showing an SSH session to vm-db-01 through the web server jump host](images/05-jump-host-ssh.png)

*Figure 9: SSH session to `vm-db-01` through `vm-web-01` (public IP redacted).*

Type `exit` to return to your own computer.

### 6. Restrict access to the database tier

Open `vm-db-01` > **Networking**, select its NSG, and add these **inbound** rules:

| Priority | Name | Source | Destination port | Protocol | Action |
|---|---|---|---|---|---|
| 100 | `Allow-Web-Subnet` | `10.0.1.0/24` | `*` | Any | Allow |
| 4000 | `Deny-Other-VNet` | Service tag `VirtualNetwork` | `*` | Any | Deny |

<img width="960" height="455" alt="Network security group inbound rules for the database VM" src="https://github.com/user-attachments/assets/9771ae3b-bdbf-4781-b8ca-456e10156b40" />

*Figure 10: Inbound rules on the database VM's NSG.*

**Why both rules?** NSGs include a default rule, `AllowVnetInBound` (priority 65000), that permits traffic from anywhere in the virtual network. An allow rule alone does not limit access to the web subnet. The deny rule overrides that default.

Allowing all ports keeps the lab simple. In production, allow only what is needed, such as TCP 3306 or 5432 from the web tier and SSH from a management source.

### 7. Verify the NSG rules with IP flow verify

IP flow verify tells you whether the effective NSG rules would allow or deny a specific connection, and it names the rule that made the decision. It tests TCP and UDP only, so use TCP port 22 instead of ping.

1. In the Azure portal, search for **Network Watcher**.
2. Select **Network diagnostic tools** > **IP flow verify**.
3. Choose your subscription, the resource group `rg-lab02-KimM`, the VM `vm-db-01`, and its network interface.
4. Enter these settings:

   | Setting | Value |
   |---|---|
   | Protocol | TCP |
   | Direction | Inbound |
   | Local IP address | `10.0.2.4` |
   | Local port | `22` |
   | Remote port | `50000` |

5. For **Remote IP address**, run each test below and select **Check** each time.

| Test | Remote IP address | Expected result | Rule named in result |
|---|---|---|---|
| From the web server | `10.0.1.4` (confirm on the web VM's **Networking** page) | Access allowed | `Allow-Web-Subnet` |
| From elsewhere in the virtual network | `10.0.0.4` | Access denied | `Deny-Other-VNet` |
| From the internet (optional) | `203.0.113.10` (a documentation-only address) | Access denied | `DenyAllInBound` (default rule) |

✅ **Check:** the first test is allowed and the others are denied, each by the rule shown above.

![IP flow verify showing access allowed from the web subnet by Allow-Web-Subnet](images/07-ipflow-allowed.png)

*Figure 11: Traffic from `10.0.1.4` (web subnet) is allowed.*

![IP flow verify showing access denied from outside the web subnet by Deny-Other-VNet](images/07-ipflow-denied.png)

*Figure 12: Traffic from `10.0.0.4` (outside the web subnet) is denied by `Deny-Other-VNet`.*

## Validation

| Test | Expected result |
|---|---|
| SSH to the web server's public IP | Connects |
| Ping `10.0.2.4` from the web server | Replies received |
| `ssh vm-db-01` from your computer (through the jump host) | Connects |
| Check `vm-db-01` for a public IP | None |
| IP flow verify, TCP 22 inbound from `10.0.1.4` | Allowed by `Allow-Web-Subnet` |
| IP flow verify, TCP 22 inbound from `10.0.0.4` | Denied by `Deny-Other-VNet` |

## Troubleshooting

| Problem | Check |
|---|---|
| Ping fails | Both VMs are in `vnet-lab02`, the database VM is in `snet-db`, and the allow rule covers protocol **Any**. |
| Cannot SSH directly to `vm-db-01` | Expected: it has no public IP. Use the jump host (Step 5). |
| `ssh vm-db-01` times out | Confirm `vm-web-01` is running, `ProxyJump vm-web-01` is in your SSH config, and `Allow-Web-Subnet` is on the database NSG. |
| SSH to web server times out | Your public IP may have changed. Update the SSH rule's source. |
| `UNPROTECTED PRIVATE KEY FILE` | Linux, macOS, or WSL: run `chmod 400 ~/.ssh/key-lab02.pem`. Windows: use the `icacls` command in Step 4. |
| `Permission denied (publickey)` | Confirm the `IdentityFile` path and that you used the same key for both VMs. |

## Security considerations

- Never commit `key-lab02.pem` to the repository.
- Redact public IP addresses, subscription IDs, and email addresses from screenshots before publishing.
- Restrict management access, or use Azure Bastion instead of exposing SSH.
- Port 80 is open, but nothing serves it until a web server is installed. Close unused ports.
- Separate subnets alone do not isolate tiers. NSG rules enforce the boundary.
- The jump host keeps the private key on your computer. Do not copy it onto the web server.

## What I learned

- [What surprised you about the default `AllowVnetInBound` rule, and why the explicit deny was needed]
- [What IP flow verify showed you that ping and SSH tests could not]
- [What you would change before using this design in production]

## Cleanup

Delete the resource group `rg-lab02-KimM` to remove the VMs, disks, public IP, and network and stop charges.
