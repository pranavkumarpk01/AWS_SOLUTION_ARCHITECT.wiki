### Welcome to the AWS Solution Architect Exam Prep!

Use this as a platform to learn and share your learnings. For any queries, feel free to drop me a message on my Instagram page: **[Learinonemin](https://www.instagram.com/learinonemin/)**.

---

#### Official Syllabus of AWS Solution Architect Exam: 
[AWS_SOLUTION_ARCHITECT](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf)

---

I am going to post the content based on the tasks and domains which are given in the official documentation. Any important pointers which you feel should be added, you can ping me on Instagram, and I will add the same while giving credit and a shoutout to you folks!

#### Overview of This Series:
[EPISODE 0](https://www.instagram.com/reel/C-92N7_yv-T/?igshid=MWNiZ281M3U3eDE4aQ==)



### Q1) Assume that there is a company X and they have some developers and QA people who want to access certain S3 buckets. What is the right approach to be followed?

**Ans:**

1. **Identify User Groups or Roles:**
   - Separate your developers and QA people into respective IAM groups (e.g., `Developers` and `QA`), or assign them specific IAM roles if they are using EC2 instances or other AWS services.

2. **Create Custom IAM Policies:**
   - You will create an IAM policy that specifies which S3 buckets (or objects within those buckets) the users or roles can access.

3. **Attach the IAM Policy to Groups/Roles:**
   - Attach the custom IAM policies to the `Developers` and `QA` groups/roles to ensure they only have access to the specific S3 buckets.

#### EXAMPLE OF A CUSTOM IAM POLICY:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::dev-bucket/*"
    }
   
  ]
}
```

### Steps to Implement

#### 1. Create IAM Groups:
- Go to the IAM console and create two groups: `Developers` and `QA`.

#### 2. Create and Attach IAM Policies:
- Create custom policies using the above JSON examples and attach the appropriate policies to the corresponding groups.
  - `Developers` for `dev-bucket`.
  - `QA` for `qa-bucket`.

#### 3. Add Users to Groups:
- Add your developers to the `Developers` group.
- Add your QA personnel to the `QA` group.


#### [EPISODE 1](https://www.instagram.com/reel/C_XuCwKyHPf/?igshid=MXF1N3hwNWZubWt4bA==)


## Q2) How can a company reduce costs for workloads with consistent usage on Amazon EC2?

**Answer:**  
Use Reserved Instances for workloads with predictable usage patterns.

# Reserved Instances (RIs)

## 1. What are Reserved Instances (RIs)?
Reserved Instances (RIs) in Amazon EC2 offer a way to save on compute costs by committing to a certain level of EC2 usage over a longer period, typically one or three years. Unlike On-Demand Instances, where you pay a fixed rate by the hour or second, Reserved Instances provide significant discounts in exchange for a long-term commitment.

## 2. Why Use Reserved Instances?
Reserved Instances are designed for applications with steady, predictable workloads that will run consistently for a long time. Examples include:
- **Web servers** with a steady stream of traffic
- **Backend services** like databases and caching layers
- **Enterprise applications** that require continuous operation

## 3. How Do Reserved Instances Help with Cost Optimization?
Reserved Instances offer up to **75% cost savings** compared to On-Demand Instances. The more predictable and continuous your usage, the more you save.

## 4. Types of Reserved Instances:
There are two primary types of Reserved Instances:

### Standard Reserved Instances:
- **Commitment Term:** 1-year or 3-year term.
- **Cost Savings:** Up to 75% compared to On-Demand.
- **Instance Flexibility:** You can modify attributes like Availability Zone or network type but not the instance type itself.

### Convertible Reserved Instances:
- **Commitment Term:** 1-year or 3-year term.
- **Cost Savings:** Up to 54% compared to On-Demand.
- **Instance Flexibility:** You can exchange the instance type during the term, which offers flexibility as your workloads evolve.

## 5. Payment Options for Reserved Instances:
AWS provides three payment options for Reserved Instances, allowing further flexibility and cost management:
- **All Upfront:** You pay the full amount upfront, resulting in the highest cost savings.
- **Partial Upfront:** You pay a portion of the cost upfront and the rest is spread across the term.
- **No Upfront:** You pay nothing upfront but still receive some cost savings compared to On-Demand pricing. Payments are made monthly.

## 6. Use Cases for Reserved Instances:
Reserved Instances are most beneficial for:
- **Production Workloads:** Applications or services that need to run continuously, such as a customer-facing website or internal system.
- **Long-term Projects:** Services that will be needed over a long period, such as enterprise resource planning (ERP) systems.
- **Stable Traffic Patterns:** Applications where traffic remains consistent over time, like file storage or regular data processing jobs.

## 7. How to Purchase Reserved Instances:
You can purchase Reserved Instances via the AWS Management Console, CLI, or API. You can specify parameters like:
- **Instance type** (e.g., t2.micro, m5.large)
- **Region and Availability Zone**
- **Operating System** (e.g., Linux, Windows)
- **Commitment term** (1 or 3 years)
- **Payment option** (All Upfront, Partial Upfront, No Upfront)

After purchasing, AWS will automatically apply the Reserved Instance pricing to any matching EC2 instances you launch.

## Q3)How to Protect Objects from Accidental Deletion in S3 Buckets:

You can protect objects from accidental deletion by enabling **S3 Versioning** via the AWS Management Console, CLI, or API. Versioning helps retain multiple versions of an object in the same bucket, ensuring that previous versions remain intact even after accidental deletions or overwrites.

You can specify parameters like:
- **Bucket Name**
- **Versioning Status** (Enabled or Suspended)

### Key Features:
- **Accidental Deletion Protection:** When an object is deleted, S3 adds a "delete marker" rather than removing it permanently. The object can be recovered by removing the delete marker.
- **Accidental Overwrite Protection:** When an object is overwritten, the previous versions remain available and can be restored.

### Benefits of S3 Versioning:
- **Data Recovery:** Enables recovery of previous versions of objects in the event of deletion or corruption.
- **Protection Against Deletion:** Mistakenly deleted files can be restored, providing an extra layer of security.
- **Resilience to Overwrites:** Past versions are retained, allowing easy recovery from accidental changes.
- **Lifecycle Rules Integration:** You can set lifecycle rules to automatically manage older versions and optimize storage costs.

### Considerations:
- **Cost:** Each version of an object is stored separately, so enabling versioning increases storage costs.
- **Complexity:** Managing versions adds complexity when accessing or modifying objects, as you may need to specify a particular version ID.


