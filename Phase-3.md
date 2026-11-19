<html>
<body>
<!--StartFragment--><h1><strong>Phase 3 — Prepare your EC2 server</strong></h1><p>Our next goal is to install the basic tools required for Docker, Kubernetes, and GitLab CI/CD.</p><h2><strong>Step 10 — Update Ubuntu</strong></h2><p>Inside your SSH terminal, run:</p><div><div><pre dir="ltr"><code>sudo apt update &amp;&amp; sudo apt upgrade -y</code></pre></div></div><h3><strong>What does this command mean?</strong></h3><div><div>
Command | Meaning
-- | --
sudo | Execute as administrator/root
apt | Ubuntu package manager
update | Refresh package lists
upgrade | Upgrade installed packages
-y | Automatically answer Yes

</div></div><p>For example, later we'll use <code>curl</code> to test your deployed API directly from EC2.</p><h2><strong>Step 12 — Verify installations</strong></h2><p>Run:</p><div><div><pre dir="ltr"><code>git --version</code></pre></div></div><div><div><pre dir="ltr"><code>curl --version</code></pre></div></div><div><div><pre dir="ltr"><code>htop</code></pre></div></div><p>Exit <code>htop</code> by pressing <span><strong>F10</strong></span> or <code>q</code>.</p><!--EndFragment-->
</body>
</html>