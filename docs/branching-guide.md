# VM-Series Firewall Bootstrap Guide (AWS) -- Choose Your Path

Pick your deployment scenario and follow the tailored path. Each branch gives you only the steps relevant to your chosen method.

> **Scope:** AWS-focused. Azure and GCP guidance coming in a future revision.

---

## Prerequisites (All Methods)

Complete these steps regardless of which bootstrap method you choose.

### Discover the VM-Series AMI

```bash
# List available VM-Series BYOL AMIs in your region
aws ec2 describe-images \
  --owners aws-marketplace \
  --filters "Name=product-code,Values=6njl1pau431dv1qxipg63mvah" \
             "Name=state,Values=available" \
  --query 'Images | sort_by(@, &CreationDate) | [-5:].{Name:Name, ImageId:ImageId, Created:CreationDate}' \
  --output table \
  --region us-west-2
```

Product codes: BYOL = `6njl1pau431dv1qxipg63mvah` | Bundle 1 = `e9yfvyj3uag5uo5j2hjikv74n` | Bundle 2 = `hd44w1chf26uv4p52cdynb2o`

### Accept Marketplace Terms

Visit the AWS Marketplace listing for your license model. Click **Continue to Subscribe** then **Accept Terms**. This is a one-time action per account per product code.

### Network Requirements

The management interface needs outbound HTTPS (443) to:
- Panorama IP address(es)
- `updates.paloaltonetworks.com` (for traditional auth-code licensing)
- DNS resolution capability

### Gather Your Information

| Item | Where to Get It |
|---|---|
| Panorama IP(s) | Your Panorama deployment |
| Device Group + Template Stack names | Panorama configuration |
| Auth code | Palo Alto Networks Customer Support Portal |
| Auto-registration PIN ID + value | CSP > Assets > VM-Series Auth Codes |
| VM auth key (Methods 2-3) | Panorama CLI: `request bootstrap vm-auth-key generate lifetime 8760` |

---

## Choose Your Bootstrap Method

### Decision Tree

```
Do you use Panorama?
  |
  +-- YES: Do you have the SW Firewall License plugin?
  |     |
  |     +-- YES --> Method 1: Panorama Licensing Plugin (recommended)
  |     |
  |     +-- NO: Do you need full config at boot (no Panorama push)?
  |           |
  |           +-- YES --> Method 4: Full Bootstrap Package
  |           |
  |           +-- NO: Do you want to avoid S3 buckets?
  |                 |
  |                 +-- YES --> Method 2: Simple User Data Bootstrap
  |                 |
  |                 +-- NO --> Method 3: S3 with config + authcodes
  |
  +-- NO (using SCM): --> SCM Bootstrap Variant
```

---

## Method 1: Panorama Licensing Plugin

**Best for:** Auto-scaling, dynamic cloud environments, production deployments.

**Why this method:** Panorama handles licensing automatically. Licenses are allocated on connect and reclaimed on disconnect. No auth codes in user data.

**Prerequisites specific to this method:**
- Panorama 10.0.0+
- VM-Series plugin 2.0.4+
- The `sw_fw_license` plugin installed on Panorama

### Panorama Setup

1. Install the plugin: **Panorama > Plugins > Check Now** -- find `sw_fw_license`, Download, Install.
2. Create a Bootstrap Definition: **Panorama > SW Firewall License > Bootstrap Definitions > Add** -- enter your auth code.
3. Create a License Manager: **Panorama > SW Firewall License > License Managers > Add** -- assign Device Group, Template Stack, set Auto Deactivate timer (1-24 hours).
4. Set the API key:
   ```
   request license api-key set key <key>
   ```
5. Click **Show Bootstrap Parameters** in the License Manager Action column. Copy the `auth-key` and `plugin-op-commands`.

### Terraform Configuration

```hcl
bootstrap_options = {
  mgmt-interface-swap                   = "enable"
  plugin-op-commands                    = "panorama-licensing-mode-on,aws-gwlb-inspect:enable,aws-gwlb-overlay-routing:enable"
  auth-key                              = "<PANORAMA-GENERATED-AUTH-KEY>"
  panorama-server                       = "10.255.247.51"
  panorama-server-2                     = "10.255.247.151"
  dgname                                = "DG-COMBINED"
  tplname                               = "STK-COMBINED-AZ-A"
  dhcp-send-hostname                    = "yes"
  dhcp-send-client-id                   = "yes"
  dhcp-accept-server-hostname           = "yes"
  dhcp-accept-server-domain             = "yes"
  vm-series-auto-registration-pin-id    = "<YOUR-PIN-ID>"
  vm-series-auto-registration-pin-value = "<YOUR-PIN-VALUE>"
}
```

### User Data Alternative

```
mgmt-interface-swap=enable;plugin-op-commands=panorama-licensing-mode-on,aws-gwlb-inspect:enable,aws-gwlb-overlay-routing:enable;auth-key=<KEY>;panorama-server=10.255.247.51;panorama-server-2=10.255.247.151;dgname=DG-COMBINED;tplname=STK-COMBINED-AZ-A;dhcp-send-hostname=yes;dhcp-send-client-id=yes;dhcp-accept-server-hostname=yes;dhcp-accept-server-domain=yes;vm-series-auto-registration-pin-id=<PIN-ID>;vm-series-auto-registration-pin-value=<PIN-VALUE>
```

**Important:** Do NOT include `authcodes` or `vm-auth-key` with this method. The plugin-generated `auth-key` replaces both.

**Skip to:** [Verification](#verification)

---

## Method 2: Simple User Data Bootstrap

**Best for:** Quick one-off deployments, dev/test environments, getting a firewall up fast.

**Why this method:** No S3 bucket, no IAM role for bucket access, no bootstrap file management. Everything is in user data.

### Generate a VM Auth Key

On Panorama CLI:

```
request bootstrap vm-auth-key generate lifetime 8760
```

Output: `VM auth key 755036225328715 generated. Expires at: 2026/03/30 12:00:00`

To view existing keys: `request bootstrap vm-auth-key show`

Key lifetime: 1-8760 hours (1 year max).

### Terraform Configuration

```hcl
bootstrap_options = {
  mgmt-interface-swap                   = "enable"
  plugin-op-commands                    = "aws-gwlb-inspect:enable,aws-gwlb-overlay-routing:enable"
  authcodes                             = "<YOUR-AUTHCODE>"
  vm-auth-key                           = "<YOUR-VM-AUTH-KEY>"
  panorama-server                       = "10.255.247.51"
  panorama-server-2                     = "10.255.247.151"
  dgname                                = "DG-COMBINED"
  tplname                               = "STK-COMBINED-AZ-A"
  dhcp-send-hostname                    = "yes"
  dhcp-send-client-id                   = "yes"
  dhcp-accept-server-hostname           = "yes"
  dhcp-accept-server-domain             = "yes"
  vm-series-auto-registration-pin-id    = "<YOUR-PIN-ID>"
  vm-series-auto-registration-pin-value = "<YOUR-PIN-VALUE>"
}
```

### User Data Alternative

```
mgmt-interface-swap=enable;plugin-op-commands=aws-gwlb-inspect:enable,aws-gwlb-overlay-routing:enable;authcodes=D1234567;vm-auth-key=755036225328715;panorama-server=10.255.247.51;dgname=DG-COMBINED;tplname=STK-COMBINED-AZ-A;dhcp-send-hostname=yes;dhcp-send-client-id=yes;dhcp-accept-server-hostname=yes;dhcp-accept-server-domain=yes;vm-series-auto-registration-pin-id=<PIN-ID>;vm-series-auto-registration-pin-value=<PIN-VALUE>
```

**Key differences from Method 1:** No `panorama-licensing-mode-on` in plugin-op-commands. Uses `authcodes` + `vm-auth-key` instead of plugin-generated `auth-key`.

**Skip to:** [Verification](#verification)

---

## Method 3: S3 Bootstrap (config + authcodes only)

**Best for:** Environments that need a structured bootstrap package but do not need to bundle PAN-OS software or content updates.

**Why this method:** More organized than user data, supports teams that manage bootstrap files in version control, but avoids the complexity of bundling large binary files.

### Create the S3 Bucket

```
s3://your-bootstrap-bucket/
  config/
    init-cfg.txt
  content/          (empty -- required directory)
  license/
    authcodes
  software/         (empty -- required directory)
```

All four directories must exist even if empty.

### Create init-cfg.txt

```
type=dhcp
panorama-server=10.255.247.51
panorama-server-2=10.255.247.151
tplname=STK-COMBINED-AZ-A
dgname=DG-COMBINED
vm-auth-key=755036225328715
hostname=fw-prod-01
dns-primary=169.254.169.253
vm-series-auto-registration-pin-id=81a75f2a-4de0-4f0e-959f-f31b5df06814
vm-series-auto-registration-pin-value=7059943c5565454db6b83cdcd305f338
```

**Syntax rules:** No spaces around `=`. One parameter per line. Use a plain text editor (no rich text).

### Create the authcodes File

Place in `/license/authcodes`:

```
D1234567
```

### Create IAM Instance Profile

The EC2 instance needs S3 read access:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::your-bootstrap-bucket",
      "arn:aws:s3:::your-bootstrap-bucket/*"
    ]
  }]
}
```

### Point the Instance to the Bucket

In user data:

```
vmseries-bootstrap-aws-s3bucket=your-bootstrap-bucket
```

**Skip to:** [Verification](#verification)

---

## Method 4: Full Bootstrap Package

**Best for:** Air-gapped deployments, zero-touch provisioning with specific PAN-OS and content versions, standalone firewalls without Panorama.

**Why this method:** The firewall boots fully configured with the exact software version, content updates, and security policies you specify. No external connectivity needed during bootstrap.

### Create the S3 Bucket

```
s3://your-bootstrap-bucket/
  config/
    init-cfg.txt
    bootstrap.xml
  content/
    panupv2-all-contents-8776-8520
  license/
    authcodes
  software/
    PanOS_vm-11.1.4-h13
  plugins/                               (optional)
    PanGPS_vm-3.0.2
```

### Create init-cfg.txt

Same format as Method 3. Include `type=dhcp` (or `type=static` with IP/mask/gateway), Panorama details, and registration parameters.

### Create bootstrap.xml

1. Log in to a reference VM-Series firewall with the desired configuration.
2. Navigate to **Device > Setup > Operations**.
3. Click **Export named configuration snapshot**, select `running-config.xml`.
4. Rename the file to exactly `bootstrap.xml` (case-sensitive).
5. Place in the `/config` directory.

Example structure:

```xml
<?xml version="1.0"?>
<config version="11.1.0" urldb="paloaltonetworks">
  <mgt-config>
    <users>
      <entry name="admin">
        <phash>$5$rounds=5000$salt$hash</phash>
        <permissions>
          <role-based><superuser>yes</superuser></role-based>
        </permissions>
      </entry>
    </users>
  </mgt-config>
  <devices>
    <entry name="localhost.localdomain">
      <network>
        <interface>
          <ethernet>
            <entry name="ethernet1/1"><layer3/></entry>
          </ethernet>
        </interface>
      </network>
      <deviceconfig>
        <system><hostname>VM-Firewall</hostname></system>
      </deviceconfig>
    </entry>
  </devices>
</config>
```

### Add Software, Content, and Plugins

- **Software:** Include ALL intermediate PAN-OS versions between the factory image and your target version.
- **Content:** Include the minimum content version required for the target PAN-OS. A version mismatch causes failure.
- **Plugins:** Optionally include a single VM-Series plugin image.

### IAM and Launch

Same as Method 3: create an IAM instance profile with S3 read access, then set user data to:

```
vmseries-bootstrap-aws-s3bucket=your-bootstrap-bucket
```

**Continue to:** [Verification](#verification)

---

## SCM Bootstrap Variant

**Best for:** Organizations using Strata Cloud Manager instead of on-premises Panorama. Requires PAN-OS 11.0+.

### Terraform Configuration

```hcl
bootstrap_options = {
  mgmt-interface-swap                   = "enable"
  panorama-server                       = "cloud"
  dgname                                = "scm_folder_name"
  dhcp-send-hostname                    = "yes"
  dhcp-send-client-id                   = "yes"
  dhcp-accept-server-hostname           = "yes"
  dhcp-accept-server-domain             = "yes"
  plugin-op-commands                    = "aws-gwlb-inspect:enable,aws-gwlb-overlay-routing:enable,advance-routing:enable"
  vm-series-auto-registration-pin-id    = "<YOUR-PIN-ID>"
  vm-series-auto-registration-pin-value = "<YOUR-PIN-VALUE>"
  authcodes                             = "<YOUR-AUTHCODE>"
}
```

Key differences:
- `panorama-server` = `"cloud"` (literal string, not an IP)
- `dgname` = SCM folder name, not a Panorama Device Group
- No `tplname`, no `auth-key`, no `vm-auth-key`

---

## Verification

These steps apply to all methods.

### CLI Verification

SSH into the firewall management interface:

```
# System status and PAN-OS version
show system info

# Running configuration
show config running

# License status
request license info

# Panorama connection
show panorama-status

# Bootstrap log details
debug logview component bts_details
```

### Panorama Verification (Methods 1, 2, 3)

1. **Panorama > Managed Devices > Summary** -- confirm the firewall appears.
2. Verify correct Device Group and Template Stack assignment.
3. For Method 1: check **Panorama > SW Firewall License > License Managers** to confirm license allocation.
4. Verification CLI on Panorama: `show plugins sw_fw_license panorama-api-requests`

### Success Criteria

- `show system info` shows the expected hostname, PAN-OS version, and operational mode
- `request license info` shows all subscriptions as active
- The firewall appears in Panorama (if applicable) under the correct Device Group and Template Stack
- For Method 4: security policies from `bootstrap.xml` are active

---

## Troubleshooting

### Quick Diagnosis

| Symptom | Likely Cause | Fix |
|---|---|---|
| Firewall stuck at `192.168.1.1` | Bootstrap failed, reverted to factory defaults | Check `init-cfg.txt` syntax (no spaces around `=`), verify S3 access |
| "Boot image error" | S3 bucket not found or IAM permissions wrong | Test IAM role: `aws s3 ls s3://your-bucket/` from a test instance |
| "No bootstrap config file" | `init-cfg.txt` missing from `/config` | Verify directory structure; all 4 dirs must exist |
| "Bad or no parameters for mandatory networking" | Malformed `init-cfg.txt` | Check for spaces, missing `type` field, or incomplete static IP config |
| "Failed to install license key using authcode" | Invalid/expired auth code | Verify in the Customer Support Portal |
| "Failed content update commits" | Content version incompatible with PAN-OS | Use the minimum content version for your target PAN-OS version |
| Firewall boots but does not appear in Panorama | Network connectivity or expired VM auth key | Verify firewall can reach Panorama on port 443; check key expiration |

### Detailed Troubleshooting Steps

1. **Read the bootstrap log:** `debug logview component bts_details`
2. **Test S3 access independently:** Launch a test EC2 with the same IAM role and run `aws s3 ls s3://your-bucket/config/`
3. **Validate init-cfg.txt:** Open in a hex editor to check for BOM markers or Windows line endings that may cause issues.
4. **Verify Panorama readiness:** The Device Group and Template Stack must exist before the firewall attempts to register.
5. **Check the AWS system log:** EC2 Console > Instance > Actions > Monitor and troubleshoot > Get system log.
6. **Check VM auth key expiration:** On Panorama: `request bootstrap vm-auth-key show`

---

## Reference Tables

### init-cfg.txt Parameters

| Parameter | Description | Required |
|---|---|---|
| `type` | `dhcp` or `static` | Yes |
| `ip-address` | Management IP | If static |
| `netmask` | Subnet mask | If static |
| `default-gateway` | Default gateway | If static |
| `hostname` | Firewall hostname | No |
| `dns-primary` | Primary DNS | No |
| `dns-secondary` | Secondary DNS | No |
| `panorama-server` | Panorama IP or `cloud` | No |
| `panorama-server-2` | Secondary Panorama IP | No |
| `tplname` | Template Stack name | For Panorama |
| `dgname` | Device Group name | For Panorama |
| `vm-auth-key` | Manual VM auth key | Methods 2-3 |
| `auth-key` | Plugin-generated key | Method 1 |
| `authcodes` | License auth code | Methods 2-4 |
| `plugin-op-commands` | Comma-separated commands | Varies |
| `mgmt-interface-swap` | `enable` for GWLB | No |
| `vm-series-auto-registration-pin-id` | Registration PIN ID | Recommended |
| `vm-series-auto-registration-pin-value` | Registration PIN value | Recommended |
| `dhcp-send-hostname` | `yes` to send hostname | No |
| `dhcp-send-client-id` | `yes` to send client ID | No |
| `dhcp-accept-server-hostname` | `yes` to accept hostname | No |
| `dhcp-accept-server-domain` | `yes` to accept domain | No |

### plugin-op-commands Values

| Command | Purpose |
|---|---|
| `panorama-licensing-mode-on` | Enable Panorama licensing (Method 1) |
| `aws-gwlb-inspect:enable` | AWS GWLB inspection |
| `aws-gwlb-overlay-routing:enable` | GWLB overlay routing |
| `advance-routing:enable` | Advanced routing (PAN-OS 11.0+) |

### Bootstrap Package Directory Structure (Methods 3-4)

```
/
  config/           init-cfg.txt (required), bootstrap.xml (Method 4 only)
  content/          Content update files (Method 4) or empty
  license/          authcodes file
  software/         PAN-OS images (Method 4) or empty
  plugins/          VM-Series plugin (optional, Method 4)
```
