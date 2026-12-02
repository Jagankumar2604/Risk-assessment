# EXPERIMENT 4
## ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE
## Reg no : 212225100018
## Name : Jagan Kumar V
### Objective
To identify storage assets in **AWS S3** and **Microsoft Azure Blob Storage**, identify possible vulnerabilities and threats, and assess their **likelihood, impact, and risk level**.

---

### 1. Software / Cloud Services Required
* AWS Account
* Microsoft Azure Account
* Web Browser
* Internet Connection

#### Cloud Services Used
| Cloud Platform | Storage Service |
| :--- | :--- |
| AWS | Amazon S3 |
| Microsoft Azure | Azure Blob Storage |

---

## PART A — AWS S3 STORAGE ASSESSMENT

### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

### Step 2: Select the S3 Bucket
1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record:
   * Bucket name: `[Enter Bucket Name]`
   * AWS Region: `[Enter AWS Region]`
   * Number/type of objects: `[Enter Number/Type of Objects]`

 **Screenshot:** <img width="1917" height="980" alt="Screenshot 2026-12-02 084655" src="https://github.com/user-attachments/assets/87aea83e-34ff-45f6-bee0-b1ed645be743" />


### Step 3: Check Block Public Access
1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**
* [ ] `ON` → Secure configuration
* [ ] `OFF` → Potential public-access risk

 **Screenshot:** <img width="1917" height="877" alt="Screenshot 2026-12-02 084824" src="https://github.com/user-attachments/assets/f2bab0db-f280-4aa1-8639-388059f71595" />


### Step 4: Check Bucket Versioning
1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   * [ ] Enabled
   * [ ] Disabled

**Security Purpose:** Versioning helps recover previous versions of objects after accidental deletion or modification.

 **Screenshot:** <img width="1917" height="915" alt="Screenshot 2026-12-02 084925" src="https://github.com/user-attachments/assets/9a422a18-3584-4c76-b89b-dd56b4f6b860" />


### Step 5: Check Default Encryption
1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type: `[Enter Encryption Type]`

Possible configurations include:
* `SSE-S3`
* `SSE-KMS`
* `DSSE-KMS`

**Security Purpose:** Encryption protects stored data from unauthorized disclosure.

**Screenshot:** <img width="1917" height="866" alt="Screenshot 2026-12-02 085051" src="https://github.com/user-attachments/assets/28bb888e-492e-4ad3-9c91-0cb03ed377b7" />


### Step 6: Check Bucket Policy
1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**
* [ ] Policy exists
* [ ] No policy

 **Note:** A missing bucket policy is **not automatically a vulnerability**. Access may be controlled through IAM and other AWS security mechanisms.

 **Screenshot:** <img width="1917" height="872" alt="Screenshot 2026-12-02 085151" src="https://github.com/user-attachments/assets/fad2b4de-09fb-408c-a601-ca3dd8b483a0" />



### Step 7: Check Object Ownership and ACL
1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration: `[Enter Configuration]`

A common secure configuration is **Bucket owner enforced**, which means:
* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

 **Screenshot:** <img width="1917" height="872" alt="Screenshot 2026-12-02 085258" src="https://github.com/user-attachments/assets/b113f05f-da78-4bb2-b7ed-ebbb5a61537b" />

### Step 8: Check Server Access Logging
1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   * [ ] Enabled
   * [ ] Disabled

**Security Purpose:** Logging helps investigate suspicious or unauthorized access to the bucket.

 **Screenshot:** <img width="1917" height="865" alt="Screenshot 2026-12-02 085334" src="https://github.com/user-attachments/assets/09654325-1ada-4679-b732-fb4af167153b" />



## RESULT
The storage assets in AWS S3 and Microsoft Azure Blob Storage were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the $\text{Likelihood} \times \text{Impact}$ method, and appropriate security mitigation measures were recommended.
