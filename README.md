<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

</head>
<body>

<header>
  <h1>osTicket Lab — Azure VM (IIS) Deployment &amp; Configuration</h1>
  <p><strong>Summary</strong><br>
    This lab documents deploying an osTicket instance on a Windows Server VM in Microsoft Azure using IIS and PHP (FastCGI).
    It covers provisioning, IIS/PHP configuration, database setup, osTicket installation, administrative configuration
    (portals, roles, departments, teams, SLAs), verification, and basic hardening.</p>
</header>

<nav aria-label="Table of contents">
  <strong>Table of contents</strong>
  <ul>
    <li>Objective</li>
    <li>Prerequisites</li>
    <li>High-level overview</li>
    <li>Step-by-step deployment &amp; configuration</li>
    <li>Verification checklist</li>
    <li>Troubleshooting tips</li>
    <li>What I learned — Challenges — Next steps</li>
    <li>Suggested commit message / PR description</li>
  </ul>
</nav>

<section id="objective">
  <h2>Objective</h2>
  <p>Deploy an Azure Windows Server VM and host <strong>osTicket</strong> using IIS + PHP. Configure the application
  and verify a full ticket lifecycle to simulate a realistic helpdesk environment suitable for inclusion in a portfolio.</p>
</section>

<section id="prerequisites">
  <h2>Prerequisites</h2>
  <ul>
    <li>Azure subscription with permissions to create VMs, public IPs, and NSGs.</li>
    <li>Familiarity with Windows Server administration, RDP, and basic networking.</li>
    <li>Basic knowledge of PHP and MySQL.</li>
    <li>osTicket package (official release recommended).</li>
    <li>RDP access to the VM.</li>
  </ul>
</section>

<section id="overview">
  <h2>High-level overview</h2>
  <ul>
    <li><strong>Platform:</strong> Azure VM (Windows Server)</li>
    <li><strong>Web stack:</strong> IIS + PHP (FastCGI / CGI)</li>
    <li><strong>Database:</strong> MySQL (local or managed)</li>
    <li><strong>App:</strong> osTicket deployed as an IIS site or virtual directory</li>
    <li><strong>Security:</strong> NSG for least-privilege access, HTTPS for web traffic, file-permission hardening after install</li>
  </ul>
</section>

<section id="steps">
  <h2>Step-by-step deployment &amp; configuration</h2>
  <p><em>The instructions assume use of the Windows GUI (Server Manager / IIS Manager). PowerShell equivalents can be added on request.</em></p>

  <h3>1. Validate ticket lifecycle</h3>
  <p>Create a ticket from the End User Portal and verify:</p>
  <img width="966" height="1207" alt="image" src="https://github.com/user-attachments/assets/8f6a595b-7733-473c-a706-e2bc6bee6047" />
  <ul>
    <li>Correct department/team assignment based on rules.</li>
    <li>SLA timers start and escalate per configuration.</li>
    <li>Agent can update status, add internal notes, and resolve the ticket.</li>
    <li>Email notifications are sent if SMTP is configured correctly.</li>
  </ul>

  <h3>2. Post-install hardening & maintenance</h3>
  <ul>
    <li>Remove installer files and tighten file permissions.</li>
    <li>Configure HTTPS (install certificate; consider Let’s Encrypt via a Windows ACME client).</li>
    <li>Configure backups or take an Azure VM snapshot.</li>
    <li>Consider migrating DB to Azure Database for MySQL for resiliency.</li>
  </ul>
</section>

<section id="checklist">
  <h2>Verification checklist</h2>
  <ul class="checklist">
    <li><label><input type="checkbox" disabled> Azure VM provisioned and RDP reachable.</label></li>
    <li><label><input type="checkbox" disabled> IIS installed and running.</label></li>
    <li><label><input type="checkbox" disabled> CGI / FastCGI enabled and PHP registered.</label></li>
    <li><label><input type="checkbox" disabled> <code>phpinfo()</code> confirms PHP active with required extensions.</label></li>
    <li><label><input type="checkbox" disabled> Database created with dedicated <code>osticket</code> user.</label></li>
    <li><label><input type="checkbox" disabled> osTicket files deployed and permissions set correctly.</label></li>
    <li><label><input type="checkbox" disabled> Web installer completed; admin account created.</label></li>
    <li><label><input type="checkbox" disabled> End user and agent portals accessible.</label></li>
    <li><label><input type="checkbox" disabled> Roles, departments, teams, users, and SLA configured.</label></li>
    <li><label><input type="checkbox" disabled> Ticket lifecycle validated end-to-end.</label></li>
    <li><label><input type="checkbox" disabled> HTTPS configured and installer artifacts removed.</label></li>
    <li><label><input type="checkbox" disabled> Backup/snapshot created.</label></li>
  </ul>
</section>

<section id="troubleshooting">
  <h2>Troubleshooting tips</h2>
  <ul>
    <li><strong>Blank pages / installer fails:</strong> enable detailed errors temporarily in IIS, check <code>C:\inetpub\logs\LogFiles</code> and the PHP error log. Confirm required PHP extensions are installed.</li>
    <li><strong>PHP files served as download / not executed:</strong> verify Handler Mappings point <code>.php</code> to the correct FastCGI php-cgi executable and that FastCGI is enabled.</li>
    <li><strong>DB connection errors:</strong> confirm DB host, port, credentials, and that the DB service is running and reachable from the VM.</li>
    <li><strong>Permission errors writing config files:</strong> temporarily grant write permissions to the App Pool identity during install and remove/restrict after.</li>
    <li><strong>Emails not sending:</strong> verify SMTP credentials, server, and outbound firewall rules (ports 25/465/587).</li>
    <li><strong>Performance issues:</strong> increase VM size or move DB to managed instance for better I/O and reliability.</li>
  </ul>
</section>

<section id="learned">
  <h2>What I learned — Challenges — Next steps</h2>

  <h3>What I learned</h3>
  <ul>
    <li>How to register and run PHP under IIS (FastCGI) on Windows Server.</li>
    <li>End-to-end deployment tasks for a PHP web application on an Azure VM.</li>
    <li>Key osTicket administration tasks (portals, roles, departments, teams, SLA).</li>
  </ul>

  <h3>Challenges</h3>
  <ul>
    <li>Matching PHP version and extensions required by the osTicket release.</li>
    <li>Setting correct file permissions for IIS identities on Windows.</li>
    <li>Reliable SMTP setup from a VM (outbound port restrictions, authentication).</li>
  </ul>

</body>
</html>
