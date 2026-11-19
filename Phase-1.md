<html>
<body>
<!--StartFragment--><h1><strong>Phase 1 — AWS setup</strong></h1><h2><strong>Step 1: Protect yourself from unexpected AWS bills</strong></h2><p>Before creating any server:</p><ol><li><div><div><p>Sign in to <span><a href="https://console.aws.amazon.com/?utm_source=chatgpt.com"><span>AWS Console</span><span></span></a></span>.</p></div></div></li><li><div><div><p>Open <span><strong>Billing and Cost Management</strong></span>.</p></div></div></li><li><div><div><p>Select <span><strong>Budgets</strong></span>.</p></div></div></li><li><div><div><p>Create a monthly cost budget.</p></div></div></li><li><div><div><p>Set a budget amount that you're comfortable with, such as <span><strong>$10 USD</strong></span>.</p></div></div></li><li><div><div><p>Add email alerts at 50%, 80%, and 100%.</p></div></div></li></ol><p>These alerts are warnings, not hard spending limits, so we'll also delete resources we no longer need.</p><h2><strong>Step 2: Open EC2</strong></h2><p>Go here:</p><span><a href="https://console.aws.amazon.com/ec2/?utm_source=chatgpt.com"><span>Open the AWS EC2 Console</span><span></span></a></span><p>Choose region:</p><p><span><strong>Asia Pacific (Mumbai) — </strong><code>ap-south-1</code></span></p><p>We'll keep all our infrastructure in the same region.</p><h2><strong>Step 3: Launch your server</strong></h2><p>Click:</p><p><span><strong>EC2 → Instances → Launch instances</strong></span></p><p>Fill in these settings:</p><div><div>
Setting | Select
-- | --
Name | rag-devops-k8s-server
AMI | Ubuntu Server 24.04 LTS
Architecture | 64-bit x86
Instance type | t3.medium for initial learning
Key pair | Create new key pair
Key pair name | rag-devops-key
Key type | RSA
Format | .pem
Storage | 30 GB gp3

</div></div><p>Do <span><strong>not</strong></span> open these ports to the internet:</p><ul><li><div><div><p>5000 — Node API</p></div></div></li><li><div><div><p>5432 — PostgreSQL</p></div></div></li><li><div><div><p>6443 — Kubernetes API</p></div></div></li><li><div><div><p>30000–32767 — Kubernetes NodePorts</p></div></div></li></ul><p>We'll access these internally through Kubernetes, Ingress or SSH tunnels when necessary.</p><h2><strong>Step 5: Launch</strong></h2><p>Click <span><strong>Launch instance</strong></span>.</p><p>Wait for these two statuses:</p><ul><li><div><div><p>Instance state: <code>Running</code></p></div></div></li><li><div><div><p>Status checks: <code>2/2 checks passed</code></p></div></div></li></ul><p>Then click your instance and copy its <span><strong>Public IPv4 address</strong></span>.</p><!--EndFragment-->
</body>
</html>Phase 1 — AWS setup
Step 1: Protect yourself from unexpected AWS bills
Before creating any server:
1. Sign in to [AWS Console](https://console.aws.amazon.com/?utm_source=chatgpt.com).
2. Open Billing and Cost Management.
3. Select Budgets.
4. Create a monthly cost budget.
5. Set a budget amount that you're comfortable with, such as $10 USD.
6. Add email alerts at 50%, 80%, and 100%.
These alerts are warnings, not hard spending limits, so we'll also delete resources we no longer need.
Step 2: Open EC2
Go here:
[Open the AWS EC2 Console](https://console.aws.amazon.com/ec2/?utm_source=chatgpt.com)Choose region:

Asia Pacific (Mumbai) — ap-south-1

We'll keep all our infrastructure in the same region.
Step 3: Launch your server
Click:

EC2 → Instances → Launch instances

Fill in these settings:
Setting	Select
Name	rag-devops-k8s-server
AMI	Ubuntu Server 24.04 LTS
Architecture	64-bit x86
Instance type	t3.medium for initial learning
Key pair	Create new key pair
Key pair name	rag-devops-key
Key type	RSA
Format	.pem
Storage	30 GB gp3

Memory warning: t3.medium has 4 GiB RAM. Running Kubernetes, PostgreSQL, your application and GitLab CI builds together is tight. This is a budget learning configuration; if we see memory pressure, we'll upgrade or move the runner elsewhere.

Download your .pem file and keep it safe on your Windows machine. Never upload it to GitLab or send it to me.
Step 4: Configure Security Group
During Launch Instance, under Network settings → Create security group, name it:

rag-devops-sg

Configure inbound rules:
Type	Port	Source
SSH	22	My IP
HTTP	80	0.0.0.0/0
HTTPS	443	0.0.0.0/0

Do not open these ports to the internet:
- 5000 — Node API
- 5432 — PostgreSQL
- 6443 — Kubernetes API
- 30000–32767 — Kubernetes NodePorts
We'll access these internally through Kubernetes, Ingress or SSH tunnels when necessary.
Step 5: Launch
Click Launch instance.

Wait for these two statuses:
- Instance state: Running
- Status checks: 2/2 checks passed
Then click your instance and copy its Public IPv4 address.