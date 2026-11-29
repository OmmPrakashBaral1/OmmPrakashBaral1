<div align="center"><h1>⚡ Omm Prakash Baral</h1><p><strong>Backend Development · Python &amp; FastAPI · AWS</strong><br/>Final-year B.Tech CSE student · Odisha, India</p><img width="620" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1500&amp;color=3E9BEC&amp;center=true&amp;vCenter=true&amp;width=620&amp;height=44&amp;lines=Building+Sellora%27s+marketplace+API;Deploying+containers+on+AWS;Learning+Node.js+through+CampusConnect" alt="Building Sellora, deploying containers on AWS, and learning Node.js through CampusConnect" /><p>
  <a href="https://omm-portfolio-woad.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-155E75?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ommprakashbaral1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:ommprakashbaral77@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge" alt="Email" /></a>
</p><p><a href="#featured-work">Projects</a> · <a href="#tools-i-use">Stack</a> · <a href="#cloud-experience">Internship</a> · <a href="#on-github">Activity</a></p></div>Featured work
<table>
<tr>
<td width="50%" valign="top">
<h3>🛍️ Sellora</h3>
<p><strong>Digital marketplace backend</strong></p>
<p>I’m building the API for listings, accounts, and orders with FastAPI and PostgreSQL.</p>
<p><a href="https://github.com/OmmPrakashBaral1/sellora"><strong>Explore the code ↗</strong></a></p>
<details>
<summary>How does the API enforce permissions?</summary>
<p>The API issues access and refresh tokens, revokes sessions on logout, and checks seller permissions before listing changes. Tests cover successful, unauthenticated, and forbidden requests.</p>
</details>
</td>
<td width="50%" valign="top">
<h3>🎓 CampusConnect</h3>
<p><strong>College-specific student marketplace · In development</strong></p>
<p>I’m building a student marketplace while learning Node.js, Express, and MongoDB.</p>
<details>
<summary>How do I keep colleges isolated?</summary>
<p>My design scopes student requests to their own college and assigns separate permissions to students, campus moderators, and platform admins. Student verification is handled through manual review.</p>
</details>
</td>
</tr>
</table>Tools I use
Focus	Technologies
APIs and databases	Python · FastAPI · PostgreSQL · SQLAlchemy
Deployment	AWS · Docker · Git
Learning through CampusConnect	Node.js · Express · MongoDB · React


Cloud experience
Cloud Computing Intern · A2R Software Consulting

I handled the AWS deployment of a mentor-provided Flask app. I set up its CI/CD workflow, connected it to RDS PostgreSQL, and configured service health checks.
<details>
<summary><strong>Inspect the deployment flow</strong></summary>1. CodeBuild built the container image from the GitHub source and pushed it to ECR.
2. ECS Fargate ran the application container. An Application Load Balancer handled traffic and health checks.
3. The application connected to PostgreSQL on Amazon RDS.
</details><details>
<summary><strong>Why did the pipeline pass while the app was down?</strong></summary>I debugged environment variables, private-subnet routing, port configuration, and security group rules. That taught me to verify that the running service is reachable after the build and image push succeed.
</details>On GitHub
I’m building Sellora’s marketplace API and using CampusConnect to learn how to enforce college-level access rules.

Browse my repositories by recent update ↗ · View contribution activity ↗
<p align="center"><strong>Open to entry-level backend roles</strong></p>
