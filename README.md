# 🧱 AWS WAFv2 – WebACL, Rules & IPSet Complete Setup Guide

---

## 📖 Overview

This document explains how to:

1. Create **IPSets** (IP allow/block lists).
2. Create **custom WAF rules** that match specific **subdomains + IP ranges**.
3. Create the **WebACL (firewall policy)**.
4. Attach the WebACL to your **ALB (EKS ingress)**.
5. Verify and manage everything end-to-end.

---

## 🧩 Architecture Summary

```
Client IP  ─▶  ALB  ─▶  AWS WAFv2 WebACL
                   ├── Rule 1 → Match Host header + IPSet A  → ALLOW
                   ├── Rule 2 → Match Host header + IPSet B  → ALLOW
                   └── Default Action (Block everything else)
```

* **Scope:** `REGIONAL` (for ALB)
* **Region:** e.g., `ap-south-1` (Mumbai) or `ap-south-2` (Hyderabad)
* **Default Action:** `Block`
* **Rule action:** `Allow` when host & IP match.

---

## 🧰 Prerequisites

* AWS CLI v2
* IAM user/role with:

  * `wafv2:*`
  * `acm:*`
  * `elasticloadbalancing:*`
* ALB (created by your EKS Ingress)
* Region determined: `ap-south-1` for DC, `ap-south-2` for DR.

---

## ⚙️ Step 1 – Create IP Sets

Each IPSet defines **allowed networks** for a set of subdomains.

### Example 1: Office /VPN IP Set

```bash
aws wafv2 create-ip-set \
  --name "alb-office-nw-uat" \
  --scope REGIONAL \
  --region ap-south-1 \
  --ip-address-version IPV4 \
  --addresses "203.0.113.0/24" "198.51.100.10/32" \
  --description "Office/VPN IPs allowed for UAT"
```

**Output:**

```json
{
  "Summary": {
    "Name": "alb-office-nw-uat",
    "Id": "68207fcf-8fd7-442c-8c3d-ebe3c2e6d02d",
    "ARN": "arn:aws:wafv2:ap-south-1:444320815966:regional/ipset/alb-office-nw-uat/68207fcf-8fd7-442c-8c3d-ebe3c2e6d02d"
  }
}
```

Copy the ARN.
Repeat this command for each environment or partner network (e.g., `default-business-rules-api-uat`, `default-digital-journey-backend-uat`, etc.).

---

## 🔍 Step 2 – Verify or Retrieve ARN Later

```bash
aws wafv2 list-ip-sets --scope REGIONAL --region ap-south-1
```

---

## 🧱 Step 3 – Build the WAF Rule JSON

Save the following as `domain-ipset-rule.json`.

```json
{
  "Name": "DomainAndIPSetRoutingRule",
  "Priority": 0,
  "Action": { "Allow": {} },
  "VisibilityConfig": {
    "SampledRequestsEnabled": true,
    "CloudWatchMetricsEnabled": true,
    "MetricName": "DomainAndIPSetRoutingRule"
  },
  "Statement": {
    "OrStatement": {
      "Statements": [
        {
          "AndStatement": {
            "Statements": [
              {
                "OrStatement": {
                  "Statements": [
                    {
                      "ByteMatchStatement": {
                        "SearchString": "chatbotserveruat.bikebazaar.com",
                        "FieldToMatch": { "SingleHeader": { "Name": "host" } },
                        "TextTransformations": [{ "Priority": 0, "Type": "LOWERCASE" }],
                        "PositionalConstraint": "EXACTLY"
                      }
                    },
                    {
                      "ByteMatchStatement": {
                        "SearchString": "idfcapiuat.bikebazaar.com",
                        "FieldToMatch": { "SingleHeader": { "Name": "host" } },
                        "TextTransformations": [{ "Priority": 0, "Type": "LOWERCASE" }],
                        "PositionalConstraint": "EXACTLY"
                      }
                    }
                  ]
                }
              },
              {
                "IPSetReferenceStatement": {
                  "ARN": "arn:aws:wafv2:ap-south-1:444320815966:regional/ipset/alb-office-nw-uat/68207fcf-8fd7-442c-8c3d-ebe3c2e6d02d",
                  "IPSetForwardedIPConfig": {
                    "HeaderName": "X-Forwarded-For",
                    "FallbackBehavior": "MATCH",
                    "Position": "FIRST"
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

👉 Add more **`AndStatement` blocks** for each subdomain group with their corresponding IPSet ARN.

---

## 🧾 Step 4 – Create the WebACL

Now create the main WebACL that will hold this rule.

```bash
aws wafv2 create-web-acl \
  --name "prod-shared-webacl" \
  --scope REGIONAL \
  --region ap-south-1 \
  --default-action Block={} \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=prod-shared-webacl \
  --rules file://domain-ipset-rule.json
```

**Output:**

```json
{
  "Summary": {
    "Name": "prod-shared-webacl",
    "Id": "a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "ARN": "arn:aws:wafv2:ap-south-1:444320815966:regional/webacl/prod-shared-webacl/a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }
}
```

Copy the WebACL ARN — you’ll use it in your Ingress annotation.

---

## 🧩 Step 5 – Attach WebACL to the ALB

You can attach the WebACL via **EKS ingress annotation** or CLI.

### Option A – EKS Ingress annotation

```yaml
metadata:
  annotations:
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:ap-south-1:444320815966:regional/webacl/prod-shared-webacl/a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Apply the ingress → the ALB controller automatically links the WAF.

### Option B – Manual CLI attachment

```bash
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:ap-south-1:444320815966:regional/webacl/prod-shared-webacl/a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
  --resource-arn arn:aws:elasticloadbalancing:ap-south-1:444320815966:loadbalancer/app/eks-shared-alb-dc/abcd1234abcd1234
```

---

## 🔁 Step 6 – Testing & Validation

### ✅ Confirm Attachment

```bash
aws wafv2 get-web-acl-for-resource \
  --resource-arn arn:aws:elasticloadbalancing:ap-south-1:444320815966:loadbalancer/app/eks-shared-alb-dc/abcd1234abcd1234
```

### ✅ Send Test Requests

| Test                                              | Expected        |
| ------------------------------------------------- | --------------- |
| Curl from an **allowed IP** and correct subdomain | ✅ 200 OK        |
| Curl from an **unauthorized IP**                  | ❌ 403 Forbidden |
| Curl from allowed IP but **wrong subdomain**      | ❌ 403 Forbidden |

Example:

```bash
curl -I -H "Host: chatbotserveruat.bikebazaar.com" https://<ALB_DNS>
```

---

## 🔒 Step 7 – Update Rules / IPSet Later

1. Get latest lock token:

   ```bash
   aws wafv2 get-web-acl --name prod-shared-webacl --scope REGIONAL --id <ID> --region ap-south-1
   ```
2. Modify the JSON to include new subdomain/IPSet.
3. Update:

   ```bash
   aws wafv2 update-web-acl \
     --name prod-shared-webacl \
     --scope REGIONAL \
     --id <ID> \
     --region ap-south-1 \
     --lock-token <LockToken> \
     --default-action Block={} \
     --rules file://domain-ipset-rule.json \
     --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=prod-shared-webacl
   ```

---

## 🧮 Step 8 – Metrics & Logging

* **CloudWatch Metrics:**
  Every rule logs counts in metric `WAFAllowedRequests` / `WAFBlockedRequests`.

* **Sampled Requests:**
  View under *WAF → WebACL → Sampled requests* to inspect real examples.

* **Logging:**
  Optionally enable WAF logs to S3 or CloudWatch Logs:

  ```bash
  aws wafv2 put-logging-configuration \
    --logging-configuration file://waf-logging.json
  ```

  *`waf-logging.json`*:

  ```json
  {
    "ResourceArn": "arn:aws:wafv2:ap-south-1:444320815966:regional/webacl/prod-shared-webacl/a1b2c3d4-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "LogDestinationConfigs": ["arn:aws:logs:ap-south-1:444320815966:log-group:/aws/waf/prod-shared-webacl"]
  }
  ```

---

## 🧹 Step 9 – Clean Up (optional)

```bash
aws wafv2 disassociate-web-acl \
  --resource-arn <ALB_ARN> \
  --region ap-south-1

aws wafv2 delete-web-acl \
  --name prod-shared-webacl \
  --id <ID> \
  --scope REGIONAL \
  --lock-token <LockToken> \
  --region ap-south-1

aws wafv2 delete-ip-set \
  --name alb-office-nw-uat \
  --id <IPSET_ID> \
  --scope REGIONAL \
  --lock-token <LockToken> \
  --region ap-south-1
```

---

## 🧠 Key Takeaways

| Item                | Purpose                      | Notes                                     |
| ------------------- | ---------------------------- | ----------------------------------------- |
| **IPSet**           | List of trusted CIDR ranges  | Create 1 per source type                  |
| **Rule**            | Combines Host header + IPSet | Action = Allow                            |
| **WebACL**          | Holds multiple rules         | Default = Block                           |
| **ALB Annotation**  | Attaches WAF to ingress      | `alb.ingress.kubernetes.io/wafv2-acl-arn` |
| **X-Forwarded-For** | Real client IP extraction    | Always include in config                  |
| **Testing**         | Curl with host header        | Expect 200 / 403 accordingly              |

---

## 🧰 Quick One-Liner Summary

```bash
# 1️⃣ Create IPSet → capture ARN
# 2️⃣ Build domain-ipset-rule.json (subdomain + ARN)
# 3️⃣ Create WebACL using that file
# 4️⃣ Attach WebACL to ALB or add annotation
# 5️⃣ Test from allowed/disallowed IPs
# 6️⃣ Update rules as new subdomains/IPs come
```

---

✅ **Now your WAF is production-ready:**
Each subdomain is strictly accessible only from its designated IP set, all other requests are automatically denied.
