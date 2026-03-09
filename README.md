# Firewall-Rules.md

# 🛡️ Firewall Management (Step-by-Step)

### Case 1 : App is Blocked (Allowing an App)
1. Open **Control Panel** > **Windows Defender Firewall**.
2. Click **Allow an app through Firewall**.
3. Click **Change Settings** > Find your App > Tick **Private & Public**.
4. Click **OK**.

### Case 2 : Block a Risky Port (Security)
1. Run `wf.msc` (Advanced Security).
2. Right-click **Inbound Rules** > **New Rule**.
3. Select **Port** > Enter Port Number (e.g., 445) > Click **Next**.
4. Select **Block the connection** > Click **Next**.
5. Name it "Block-Unused-Port" and Click **Finish**.

# 🛡️ Windows Firewall Advanced Troubleshooting SOP

In an enterprise IT environment, Firewall issues often block critical services like file sharing, VPNs, and remote access. This SOP outlines professional troubleshooting steps for advanced firewall cases.

---

## 🛠️ Case 3: Enabling File & Printer Sharing (SMB Protocol)
**Problem:** Users are unable to access shared network folders (Error: "Network path not found").
**Logic:** The Firewall is blocking **Server Message Block (SMB)** and NetBIOS traffic, which are essential for internal file sharing.

### **Step-by-Step Solution:**
1.  Open **Advanced Firewall Settings** by typing `wf.msc` in the Run dialog (`Win + R`).
2.  Navigate to **Inbound Rules** in the left pane.
3.  Locate and **Enable** the following predefined rules:
    *   `File and Printer Sharing (SMB-In)`
    *   `File and Printer Sharing (NB-Name-In)`
    *   `File and Printer Sharing (NB-Session-In)`
4.  Right-click each rule and select **Enable Rule**.
5.  **Verification:** Attempt to access the shared folder via UNC path (e.g., `\\ComputerName\SharedFolder`).

---

## 🛠️ Case 4: Fixing VPN Connectivity Failures (Port Configuration)
**Problem:** Remote employees (WFH) cannot establish a VPN connection to the office network.
**Logic:** The local firewall is blocking specific ports required for **IPsec** or **PPTP** tunneling.

### **Step-by-Step Solution:**
1.  In `wf.msc`, click on **Outbound Rules** and select **New Rule...**
2.  Select **Port** > Click **Next**.
3.  Choose **UDP** and enter specific ports: `500, 4500` (Common for IPsec/IKEv2).
4.  Click **Next** > Select **Allow the connection**.
5.  Apply the rule to all profiles (Domain, Private, Public).
6.  Name the rule `Allow-VPN-Outbound` and click **Finish**.

---

## 🛠️ Case 5: Blocking a Malicious IP Address (Security Hardening)
**Problem:** A specific external IP address is identified as a threat or source of unauthorized login attempts.
**Logic:** Using the **Scope** feature in Firewall rules to target and block specific Remote IP addresses.

### **Step-by-Step Solution:**
1.  In `wf.msc`, right-click **Inbound Rules** > **New Rule...**
2.  Select **Custom** > Click **Next** until you reach the **Scope** window.
3.  Under "Which remote IP addresses does this rule apply to?", select **"These IP addresses"** and click **Add**.
4.  Enter the specific IP (e.g., `103.23.xx.xx`) and click **OK**.
5.  In the **Action** window, select **Block the connection**.
6.  Name the rule `Block-Malicious-IP-Source` and click **Finish**.

# 🛡️ Firewall Case 6: Enabling Ping Response (ICMPv4)

In an enterprise network, if you cannot `ping` a machine that is online, the Windows Firewall is likely blocking the **ICMP (Internet Control Message Protocol)** traffic. 

### 🔍 Problem Statement:
- **Issue:** User/Admin gets "Request Timed Out" when pinging a remote or local workstation.
- **Cause:** Inbound ICMP Echo Request is disabled in Windows Defender Firewall for security by default.

---

### 🛠️ Step-by-Step Resolution (SOP):

1. **Open Advanced Settings:**
   - Press `Win + R`, type **`wf.msc`**, and hit **Enter**.
   - This opens *Windows Defender Firewall with Advanced Security*.

2. **Navigate to Inbound Rules:**
   - On the left-side pane, click on **Inbound Rules**.

3. **Locate the ICMP Rule:**
   - Scroll down the list to find the rule named:  
     **`File and Printer Sharing (Echo Request - ICMPv4-In)`**.
   - *Note:* Look for the one with the Profile set to **Domain** or **Private** (depending on your network).

4. **Enable the Rule:**
   - Right-click on the rule and select **Enable Rule**.
   - The icon will turn green, indicating the rule is now active.

5. **Verification:**
   - Open Command Prompt (CMD) and run: `ping [Target_IP_Address]`
   - You should now receive successful replies from the machine.

---

