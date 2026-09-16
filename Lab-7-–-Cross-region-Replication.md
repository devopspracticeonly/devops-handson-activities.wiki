# 🌍 Scenario: Disaster Recovery — S3 Cross-Region Replication

## 🎯 Objective

Configure **Amazon S3 Cross-Region Replication (CRR)** to replicate objects from a source bucket in **US East (N. Virginia)** to a destination bucket in **Mumbai (ap-south-1)**.

### Architecture

```text
                DISASTER RECOVERY

              US-EAST-1
            Source Bucket
                  │
                  │
                  │  Cross-Region Replication
                  ↓
              AP-SOUTH-1
            Mumbai Bucket
             DR / Replica
```

---

# 🛠️ Requirements

Complete the following configuration:

* [ ] Create the **US-East-1 source bucket**
* [ ] Create the **Mumbai destination bucket**
* [ ] Enable **Versioning** on both buckets
* [ ] Create an **IAM replication role**
* [ ] Configure **Cross-Region Replication**
* [ ] Upload test objects
* [ ] Verify objects are replicated to Mumbai
* [ ] Test the Disaster Recovery setup

---

# 🧪 Activity

## Step 1 — Create Source Bucket

Create an S3 bucket in:

```text
Region: us-east-1
Role: Source
```

Example:

```text
my-dr-source-us-east-1
```

---

## Step 2 — Create Destination Bucket

Create another S3 bucket in:

```text
Region: ap-south-1
Location: Mumbai
Role: Destination / DR
```

Example:

```text
my-dr-destination-mumbai
```

> Bucket names must be globally unique.

---

## Step 3 — Enable Versioning

Enable **Versioning** on both buckets.

### Source Bucket

```text
US-East-1
    ↓
Versioning: Enabled
```

### Destination Bucket

```text
Mumbai
    ↓
Versioning: Enabled
```

### Verify

Check the bucket properties and confirm:

```text
Bucket Versioning: Enabled
```

---

# 🔐 Step 4 — Create IAM Replication Role

Create an IAM role that allows the S3 replication process to:

* Read objects from the source bucket
* Read object versions
* Replicate objects
* Write replicated objects to the destination bucket

Architecture:

```text
                  IAM Role
                     │
                     ↓
                  Amazon S3
                 /         \
                ↓           ↓
        Read Source      Write Destination
```

### Activity

Create an IAM role with:

```text
Trusted Service:
    S3

Role Purpose:
    S3 Cross-Region Replication
```

Attach the required permissions for source and destination buckets.

---

# 🔄 Step 5 — Configure Cross-Region Replication

Open the **US-East-1 source bucket**.

Navigate to:

```text
S3
 ↓
Source Bucket
 ↓
Management
 ↓
Replication Rules
 ↓
Create Replication Rule
```

Configure:

```text
Source:
    US-East-1 Bucket

Destination:
    Mumbai Bucket
    ap-south-1

IAM Role:
    Replication Role
```

Enable the replication rule.

---

# 📤 Step 6 — Upload Test Objects

Upload test files to the source bucket.

Example:

```text
test.txt
application.log
backup.txt
```

Source:

```text
US-East-1
└── my-dr-source-us-east-1
    ├── test.txt
    ├── application.log
    └── backup.txt
```

---

# 🔍 Step 7 — Verify Replication

Open the Mumbai destination bucket.

Expected result:

```text
Mumbai
└── my-dr-destination-mumbai
    ├── test.txt
    ├── application.log
    └── backup.txt
```

Verify that the objects uploaded to the source bucket appear in the destination bucket.

---

# 🧪 Step 8 — Test Versioning

Modify an existing object in the source bucket.

For example:

```text
test.txt → Version 1
```

Update the file:

```text
test.txt → Version 2
```

Verify that multiple versions are maintained.

```text
test.txt
 ├── Version 1
 └── Version 2
```

Check the destination bucket and verify the replicated versions according to the configured replication behavior.

---

# 🚨 Disaster Recovery Test

### Scenario

Assume the primary S3 bucket in **US-East-1** is unavailable.

The replicated data should be available in:

```text
US-East-1
    ❌ Primary
       │
       │
       ↓
AP-SOUTH-1
    ✅ DR / Replica
```

### Activity

Verify that:

1. Objects exist in the Mumbai bucket.
2. Object versions are available as expected.
3. The replication rule is enabled.
4. The IAM replication role has the required permissions.
5. New test objects continue to replicate.

---

# 🔧 Troubleshooting

If an object is not replicated, check the following:

### 1. Versioning

Verify that versioning is enabled on **both buckets**.

```text
Source      → Versioning Enabled
Destination → Versioning Enabled
```

### 2. Replication Rule

Check:

```text
Source Bucket
     ↓
Management
     ↓
Replication Rules
```

Verify that the rule is enabled.

### 3. IAM Role

Verify that the replication role has the required permissions to:

```text
Read Source
     ↓
Replicate
     ↓
Write Destination
```

### 4. Destination Region

Verify that the destination bucket is located in:

```text
ap-south-1
```

### 5. Replication Status

Check the replication status of the object in the S3 console.

---

# 🎯 Expected Outcome

At the end of this activity:

```text
┌──────────────────────┐
│      US-EAST-1       │
│   Source S3 Bucket   │
│                      │
│  test.txt            │
│  backup.txt          │
└──────────┬───────────┘
           │
           │ S3 Cross-Region
           │ Replication
           ↓
┌──────────────────────┐
│      AP-SOUTH-1      │
│   Mumbai S3 Bucket   │
│      DR Replica      │
│                      │
│  test.txt            │
│  backup.txt          │
└──────────────────────┘
```

### ✅ Learning Outcome

You should understand how to configure **S3 Cross-Region Replication for Disaster Recovery**, including:

* S3 Versioning
* IAM replication roles
* Cross-region replication
* Object replication verification
* Basic DR testing
* Replication troubleshooting
