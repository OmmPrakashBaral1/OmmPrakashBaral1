<p align="center">
  <img width="100%" src="./assets/sellora-system.svg" alt="Animated isometric illustration of the Sellora backend with three layers for authentication, listings and orders" />
</p>

# Omm Prakash Baral

**Backend developer in training · Final-year B.Tech CSE**

I’m building Sellora with Python, FastAPI, and PostgreSQL. During my cloud internship at A2R, I deployed a containerized Flask app on AWS and debugged the network and service configuration when it failed to start serving traffic.

[**Open Sellora ↗**](https://github.com/OmmPrakashBaral1/sellora) · [Portfolio ↗](https://omm-portfolio-woad.vercel.app/) · [LinkedIn ↗](https://www.linkedin.com/in/ommprakashbaral1/)

## Explore the Sellora backend

Sellora is a digital marketplace I’m building. Open a matching layer below to see what happens behind the API.

<details>
<summary><strong>🔐 Authentication</strong> · What happens after sign-in?</summary>

The API issues access and refresh tokens. Logging out revokes the session.

`Sign in → issue tokens → authenticate requests → revoke session on logout`

</details>

<details>
<summary><strong>📦 Listings</strong> · Can a buyer manage a listing?</summary>

The API checks authentication and role permissions before allowing listing management. My tests cover successful requests, missing authentication, and insufficient permissions.

`Incoming request → verify token → check role → handle request`

</details>

<details>
<summary><strong>🧾 Orders</strong> · Where does order logic live?</summary>

Orders have their own API router, alongside authentication, products, and users. I’m keeping each area’s routes organized so I can work on marketplace features independently.

</details>

## AWS deployment

**Cloud Computing Intern · A2R Software Consulting**

A mentor supplied the Flask starter app. I handled the deployment through CodeBuild, ECR, and ECS Fargate and connected it to RDS PostgreSQL.

<details>
<summary><strong>Why did the pipeline pass while the service stayed down?</strong></summary>

I worked through the application environment, private-subnet routing, container port settings, and security group rules. The experience taught me to check the running service and its health checks after the pipeline finishes.

</details>

I’m also learning Node.js and Express through CampusConnect, where I’m working through how to scope data and permissions to a student’s college.
