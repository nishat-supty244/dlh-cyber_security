
# MedDefense IAM Policy Analysis

## Policy 1: MedDefenseSIEMLogReader Violations

### Original Policy Violations

The original `MedDefenseSIEMLogReader` policy granted excessive permissions.

1. **Unrestricted S3 access**
   - The policy used `s3:*`, granting every S3 action.
   - The resource was set to `*`, allowing access to all S3 buckets and objects.
   - A SIEM log reader only needs to list and read objects from the designated SIEM log bucket.

2. **Excessive CloudWatch Logs permissions**
   - The policy used `logs:*`, granting permissions beyond writing log events.
   - It allowed access to all CloudWatch Logs resources.

3. **Unnecessary CloudWatch permissions**
   - The policy included `cloudwatch:*`.
   - This grants broad access to CloudWatch monitoring and metrics operations, which are not required for the specified log-writing task.

### Corrections Applied

- Replaced `s3:*` with:
  - `s3:ListBucket`
  - `s3:GetObject`
- Restricted bucket listing to:
  `arn:aws:s3:::meddefense-siemlog-prod`
- Restricted object reading to:
  `arn:aws:s3:::meddefense-siemlog-prod/*`
- Replaced `logs:*` with:
  - `logs:CreateLogStream`
  - `logs:PutLogEvents`
- Restricted CloudWatch Logs permissions to the `/aws/lambda/siem-log-reader` log group.
- Removed the unnecessary `cloudwatch:*` permission.

### Security Benefit

The corrected policy follows least privilege. The SIEM reader can access only the required log bucket and write logs to the designated Lambda log group. It cannot modify or delete S3 data or access unrelated buckets.

---

## Policy 2: MedDefenseEHRBackupRole Violations

### Original Policy Violations

The original `MedDefenseEHRBackupRole` policy granted unrestricted access to S3 and KMS.

1. **Unrestricted S3 access**
   - The policy used `s3:*`.
   - The resource was `*`, allowing access to all S3 buckets and objects.
   - This could expose sensitive EHR data outside the backup environment.

2. **Unrestricted KMS access**
   - The policy used `kms:*`.
   - The resource was `*`, allowing access to all KMS keys.
   - This could allow unnecessary encryption and decryption operations involving other protected data.

### Corrections Applied

- Restricted S3 access to:
  `meddefense-ehr-backup-prod`
- Allowed only the required S3 operations:
  - `s3:ListBucket`
  - `s3:GetObject`
  - `s3:PutObject`
- Separated the bucket ARN from the object ARN because S3 bucket-level and object-level permissions require different resource formats.
- Restricted KMS access to:
  `arn:aws:kms:us-east-1:123456789012:key/mrk-abc123def456`
- Replaced `kms:*` with:
  - `kms:GenerateDataKey`
  - `kms:Decrypt`

### Security Benefit

The corrected policy limits the backup role to the designated EHR backup bucket and its required encryption key. This reduces the risk of unauthorized access to other storage locations or encryption keys.

The selected KMS actions assume the role must both create backups and restore them. Additional permissions should only be introduced if the actual backup process requires them.

---

## Policy 3: MedDefenseBreakGlassAdmin Violations

### Original Policy Violations

The original `MedDefenseBreakGlassAdmin` policy granted unrestricted administrator access.

1. **No MFA requirement**
   - The policy did not require multi-factor authentication.
   - Compromised credentials could potentially be used without an additional authentication factor.

2. **No source IP restriction**
   - The policy allowed access from any IP address.
   - Emergency administrator access was not limited to an approved network.

3. **Unrestricted administrator permissions**
   - The policy used `Action: "*"`.
   - The policy used `Resource: "*"`.
   - Although emergency administrator access must retain broad permissions, it needs additional safeguards.

### Corrections Applied

- Preserved emergency administrator access using `Action: "*"` and `Resource: "*"`.
- Added an MFA condition requiring:
  `aws:MultiFactorAuthPresent = true`
- Added an IP restriction allowing access only from:
  `198.51.100.0/24`
- Added an explicit Deny statement for requests without MFA.
- Added an explicit Deny statement for requests outside the approved IP range.

### Security Benefit

The corrected policy preserves the ability to perform emergency administrative operations while introducing additional access controls.

MFA reduces the risk of unauthorized access using stolen credentials. The IP restriction limits emergency access to the approved network. Explicit Deny statements ensure that requests failing these conditions cannot obtain permissions through another Allow statement.

---

## Least Privilege Summary

| Policy | Original Problem | Correction |
|---|---|---|
| SIEM Reader | Unrestricted S3 and CloudWatch permissions | Limited S3 read/list and CloudWatch Logs write permissions |
| EHR Backup | Unrestricted S3 and KMS permissions | Scoped S3 access and limited KMS actions |
| Break-Glass Admin | Unrestricted administrator access without safeguards | Preserved admin capability with MFA and IP restrictions |

The corrected policies apply the principle of least privilege by granting only the permissions required for each role's intended purpose.

Key improvements include:

- Replacing wildcard service permissions with specific actions.
- Restricting resources to designated buckets, objects, log groups, and KMS keys.
- Separating bucket-level and object-level permissions.
- Requiring MFA for emergency administrator access.
- Restricting emergency access to an approved IP range.
- Using explicit Deny statements for critical emergency access conditions.

---

## Residual Risk and Operational Notes

Although the corrected policies reduce excessive permissions, some risks remain.

1. **Break-glass administrator access**
   - The emergency role still has full administrator permissions.
   - It should be used only during genuine emergencies.
   - All emergency access should be logged, monitored, and reviewed.
   - Access should be tested periodically to ensure that the emergency procedure works.

2. **MFA enforcement**
   - The permissions policy checks the MFA context.
   - The role trust policy or identity provider should also enforce MFA during role assumption.
   - The emergency access process must use credentials that carry the expected MFA context.

3. **IP address restrictions**
   - The example range `198.51.100.0/24` is reserved for documentation.
   - It must be replaced with the organization's actual approved public IP range.
   - Changes to network infrastructure may require policy updates.

4. **EHR backup and restoration**
   - The selected S3 and KMS permissions assume both backup creation and restoration are required.
   - Multipart uploads, backup lifecycle management, or other backup-tool features may require additional permissions.
   - Any additional permission should be justified by an operational requirement.

5. **CloudWatch Logs**
   - The SIEM policy assumes that the Lambda log group already exists.
   - If the application must create the log group, a separate narrowly scoped permission may be required.

6. **Continuous monitoring**
   - IAM policies should be reviewed regularly.
   - AWS CloudTrail can be used to monitor API activity and investigate unusual access.
   - Unused permissions should be removed following periodic access reviews.

The corrected policies provide a more secure baseline for MedDefense by reducing unnecessary permissions while preserving the operational access required by each role.
