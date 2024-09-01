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

