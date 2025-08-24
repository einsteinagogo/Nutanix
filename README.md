# Minisforum MS-A2 — Can it run **Nutanix**?

**Series:** Minisforum MS-A2 — Part 17 • **#homelab**
**Goal:** Quick, copy‑paste setup notes and cluster tweaks for a tiny‑but‑mighty MS‑A2 running Nutanix.

> ⚠️ **Heads‑up:** The commands below are intended for a lab. Review every IP and name for your environment before running. If you spot `21mm` in an IP, that’s likely a stray suffix — correct to the actual CVM IP (e.g., `141.245.138.21`).

---

## Prereqs (at a glance)

* CVM(s) deployed and reachable (SSH)
* Foundation/bootstrap complete for your nodes
* DNS & NTP reachable from the CVM network
* You have credentials with sufficient privileges (ncli/cluster)

---

## Create/Start the Cluster

> **Choose your redundancy factor:**
>
> * **RF1** for single‑disk/test labs
> * **RF2** if you have **two** data disks

```bash
# Create the cluster (RF1)
cluster -s 141.245.138.21mm --redundancy_factor=1 create

# Create the cluster (RF2) — use this if you have two data disks
cluster -s 141.245.138.21mm --redundancy_factor=2 create

# Start cluster services
cluster start
```

> 💡 *Tip:* If the `-s` IP contains an unexpected suffix (e.g., `21mm`), fix it to your exact CVM IP: `cluster -s 141.245.138.21 --redundancy_factor=1 create`.

---

## Basic Cluster Identity & Networking (ncli)

```bash
# Rename the cluster
ncli cluster edit-params new-name=cyrus-nutanix

# Set external cluster IP (for Prism, etc.)
ncli cluster set-external-ip-address external-ip-address=141.245.138.22
```

---

## DNS Settings

```bash
# Add internal DNS servers
ncli cluster add-to-name-servers servers=141.245.138.113
ncli cluster add-to-name-servers servers=141.245.138.112

# Remove public DNS (if previously set)
ncli cluster remove-from-name-servers servers=8.8.8.8
ncli cluster remove-from-name-servers servers=8.8.4.4
```

---

## NTP Settings

```bash
# Add internal NTP servers
ncli cluster add-to-ntp-servers servers=141.245.137.52
ncli cluster add-to-ntp-servers servers=141.245.137.54

# Remove pool NTP (if previously set)
ncli cluster remove-from-ntp-servers servers=0.pool.ntp.org
ncli cluster remove-from-ntp-servers servers=1.pool.ntp.org
```

---

## Verification Snippets

```bash
# Check cluster status
cluster status

# Confirm redundancy factor and name
ncli cluster info | egrep "Redundancy Factor|Cluster Name|External IP"

# Show DNS & NTP config
ncli cluster get-name-servers
ncli cluster get-ntp-servers
```

---

## Troubleshooting Quickies

* **Cluster create fails:**

  * Verify the CVM IP after `-s` and remove any stray characters (e.g., `mm`).
  * Ensure CVM can resolve your DNS/NTP servers and that ports are open.
* **Prism not reachable:**

  * Re‑check `set-external-ip-address` and upstream routing/ARP.
* **Time drift warnings:**

  * Confirm NTP reachability and that both servers are correct and in sync.

---

## Notes

* These commands are safe to re‑run for *idempotent* operations (e.g., adding a DNS server that’s already present will error harmlessly). Remove entries before changing order or replacing values.
* Substitute hostnames for IPs if you prefer, **after** DNS is working.

---

### Attribution / Context

This snippet supports the **Minisforum MS‑A2** homelab series (Part 17): *“Can it run Nutanix?”*. Copy, adapt, and PR improvements as you discover optimizations for the MS‑A2 form factor.
