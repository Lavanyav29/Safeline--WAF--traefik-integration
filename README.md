# SafeLine WAF Integration with Traefik

### A Docker Swarm-based Web Application Firewall Implementation

![SafeLine WAF](https://img.shields.io/badge/Security-SafeLine_WAF-blue)
![Reverse Proxy](https://img.shields.io/badge/Reverse_Proxy-Traefik-24A1C1)
![Containerization](https://img.shields.io/badge/Containerization-Docker-2496ED)
![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey)

## 1. Project Overview

This project involved deploying and integrating **SafeLine Web Application Firewall (WAF)** with **Traefik Reverse Proxy** in an existing Docker Swarm-based server environment.

The primary objective was to introduce an additional web application security layer into the existing traffic-routing architecture. Instead of relying only on reverse-proxy routing, incoming HTTP requests were inspected through SafeLine before being forwarded to the backend application.

The implementation involved configuring the SafeLine detection service, integrating the SafeLine Traefik plugin, establishing communication between Docker services across the relevant network, and validating the integration through controlled security tests.

The project also involved troubleshooting service communication, investigating detection errors, inspecting container logs, and confirming that malicious test requests were blocked successfully.

### Project Objectives

- Deploy and configure SafeLine WAF in a containerized environment.
- Integrate SafeLine with an existing Traefik reverse proxy.
- Establish communication between Traefik and the SafeLine detector.
- Apply WAF inspection to application traffic through Traefik middleware.
- Preserve normal HTTPS application routing.
- Test normal and potentially malicious HTTP requests.
- Verify blocked requests through HTTP responses and SafeLine security events.
- Monitor service health and investigate integration errors.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| SafeLine WAF | Web application traffic inspection and protection |
| Traefik | Reverse proxy and traffic routing |
| SafeLine Traefik Plugin | Connects Traefik middleware with SafeLine detection |
| Docker | Container runtime |
| Docker Swarm | Container orchestration environment |
| Linux / Ubuntu | Server operating environment |
| SSH | Secure remote administration |
| HTTP / HTTPS | Application traffic and validation |

### Component Details

- **SafeLine WAF:** Inspects incoming web requests and identifies potentially malicious traffic.
- **Traefik:** Handles incoming application traffic and routes requests to the appropriate backend.
- **SafeLine Traefik Plugin:** Connects the reverse-proxy middleware to the SafeLine detection service.
- **SafeLine Detector:** Receives detection requests from the plugin and returns inspection results.
- **Docker Swarm:** Provides the container networking and service environment used by the deployment.

## 3. Architecture

The integration uses Traefik as the application traffic entry point and SafeLine as the request-inspection layer.

<img width="1362" height="1042" alt="image" src="https://github.com/user-attachments/assets/348cb487-c3af-4ab9-867d-886b28b840f0" />

### Architecture Explanation

1. A client sends an HTTP or HTTPS request to the application.
2. Traefik receives the incoming request and evaluates its configured router.
3. The router applies the SafeLine middleware.
4. The middleware communicates with the SafeLine detector over the configured TCP endpoint.
5. The detector evaluates the request and returns its inspection result.
6. Requests allowed by the inspection flow continue to the backend application.
7. Requests identified as malicious are blocked, returning an HTTP 403 response.

The diagram represents the logical request flow. It does not expose production IP addresses, hostnames, or internal network configuration.

## 4. Infrastructure and Deployment Environment

The implementation was performed on an existing Linux server running Docker Swarm and an existing Traefik reverse proxy.

The environment already hosted other application services, so the WAF integration had to be designed without disrupting the existing reverse-proxy entry points.

### Existing Infrastructure

- Linux-based server environment.
- Docker Engine and Docker Swarm.
- Traefik reverse proxy.
- Existing application containers.
- Docker overlay networking.
- HTTPS routing through Traefik.

### Deployment Considerations

The existing Traefik service was already responsible for handling web traffic on ports 80 and 443.

The standard SafeLine deployment architecture includes a Tengine component that can use host networking. Starting that component with its default host-network configuration would conflict with the existing reverse proxy's use of those ports.

Therefore, the integration approach focused on connecting the SafeLine detection service directly to Traefik through its plugin rather than replacing the existing reverse proxy.

This allowed the existing Traefik routing architecture to remain in place.

## 5. SafeLine WAF Deployment

SafeLine components were deployed in the Docker environment.

The SafeLine detector was configured to listen for detection traffic on TCP port 8000.

The detector was connected to the relevant Docker networks so that the existing Traefik service could communicate with it.

### Detector Configuration

The integration used the following settings:

| Setting | Configuration |
|---|---|
| Detector service | SafeLine Detector |
| Container image | chaitin/safeline-detector-g |
| Detection port | TCP 8000 |
| Listener | 0.0.0.0 |
| Communication | Internal Docker networking |

The detector's internal TCP endpoint was made reachable from the Traefik service through the shared Docker overlay network.

No public exposure of the detector port was required for this integration.

### Service Verification

The detector was checked to confirm:

- Container health.
- Service availability.
- TCP port 8000 listening state.
- Docker network connectivity.
- Communication with the Traefik service.

## 6. Traefik Integration

The next stage involved integrating SafeLine with the existing Traefik reverse proxy.

The official SafeLine Traefik plugin was used:

**Plugin:** `github.com/chaitin/traefik-safeline`

**Plugin version:** `v1.4.0`

The integration involved two configuration areas.

### A. Static Plugin Configuration

The SafeLine plugin was declared in Traefik's static configuration.

This made the plugin available to Traefik so that it could be referenced by dynamic middleware configuration.

### B. Dynamic Middleware Configuration

A middleware was configured to connect to the SafeLine detector.

The important integration settings were:

| Setting | Value |
|---|---|
| Middleware | SafeLine |
| Detector address | `safeline-detector:8000` |
| Pool size | `1` |
| Plugin | `traefik-safeline` |
| Plugin version | `v1.4.0` |

The detector was accessed using its Docker service name rather than a public IP address.

### C. Router and Backend Configuration

The application test router was configured to use the SafeLine middleware.

The backend test application was hosted separately and accessed through its internal Docker service endpoint.

The HTTP router was also configured to redirect traffic to HTTPS.

This allowed the test application to be accessed through the existing Traefik routing layer while applying SafeLine inspection.

## 7. Docker Networking and Service Communication

One of the important parts of this implementation was establishing communication between Traefik and the SafeLine detector.

The detector was connected to both:

- The SafeLine internal Docker network.
- The existing Docker Swarm overlay network used by Traefik.

The production Traefik service and the SafeLine detector shared the overlay network, allowing internal communication without exposing the detector service publicly.

### Communication Flow

<img width="478" height="964" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/9da85660-8837-49cc-8df9-dbc19c7d9ec0" />

### Troubleshooting Network Communication

During the initial integration, detector communication errors were observed.

The troubleshooting process included:

- Checking detector container health.
- Verifying the TCP listener on port 8000.
- Reviewing Traefik container logs.
- Reviewing SafeLine detector logs.
- Checking Docker network membership.
- Verifying the detector endpoint.
- Investigating TCP connection errors and broken-pipe messages.

An important finding was that the SafeLine plugin uses the T1K detection communication protocol. A normal HTTP request to the detector port is not a valid way to test this protocol.

After the integration was corrected and validated, the normal and security test requests produced the expected results.

## 8. Secure Management Access Through SSH

The SafeLine management dashboard was accessed using a local SSH tunnel.

Instead of making the management interface directly accessible over the public network, an SSH port-forwarding connection was used.

### Access Flow

<img width="460" height="964" alt="mermaid-diagram (1)" src="https://github.com/user-attachments/assets/23592a45-5a4e-45c4-88ae-52c906349c3c" />

This provided a secure method for accessing the SafeLine dashboard during configuration and verification.

The SSH tunnel was used for management access. It was not the communication channel used by Traefik to send detection requests to the SafeLine detector.

## 9. Security Testing and Validation

After completing the integration, controlled HTTP requests were sent through the Traefik application route to validate the WAF behavior.

The tests focused on three areas:

1. Normal application traffic.
2. SQL injection test requests.
3. Cross-site scripting (XSS) test requests.

### A. Normal Request Test

Normal requests were sent through the configured HTTPS application route.

**Expected result:** Requests should pass through the WAF and reach the backend application.

**Observed result:**

- 10 requests tested.
- 10 requests returned HTTP 200.
- Normal application access remained functional.

### B. SQL Injection Test

Controlled SQL injection test requests were sent through the application route.

**Expected result:** Requests identified as SQL injection attempts should be blocked.

**Observed result:**

- 10 requests tested.
- 10 requests returned HTTP 403.
- SafeLine blocked the tested requests.

### C. Cross-Site Scripting (XSS) Test

A controlled XSS test request was sent through the application route.

**Observed result:**

- HTTP status: 403.
- Response time: approximately 0.110 seconds.
- Response message: `blocked by Chaitin SafeLine Web Application Firewall`.
- A corresponding security event was recorded in SafeLine.

The event was also verified through the SafeLine management dashboard, where the action was shown as Blocked and the attack type was identified as XSS.

### Test Results Summary

| Test Scenario | Requests | Expected Result | Observed Result |
|---|---:|---|---|
| Normal requests | 10 | HTTP 200 | 10/10 HTTP 200 |
| SQL injection | 10 | HTTP 403 | 10/10 HTTP 403 |
| XSS | 1 | HTTP 403 | HTTP 403 |
| XSS event verification | 1 | Blocked event | Confirmed in SafeLine |

<details>
<summary>Validation interpretation</summary>

The results demonstrate that the configured WAF integration allowed the tested normal requests and blocked the specific SQL injection and XSS test requests.

These results represent controlled validation tests, not a complete penetration test or a guarantee against all web attacks.

</details>

## 10. Monitoring and Log Verification

Service logs and SafeLine security events were used to investigate and validate the integration.

The following areas were checked:

- Traefik container logs.
- SafeLine detector logs.
- Docker container health and restart status.
- Detector TCP listener.
- HTTP response status codes.
- SafeLine attack event records.

### Event Verification

After the XSS test returned HTTP 403, the corresponding event was located in the SafeLine dashboard.

The event confirmed:

- Action: Blocked.
- Attack type: XSS.
- A matching security event was recorded.

The integration was also checked for matching detector communication errors. No matching detector errors were observed in the final 10-minute stability check.

## 11. Challenges and Troubleshooting

The integration involved several practical infrastructure challenges.

| Challenge | Investigation / Resolution |
|---|---|
| Existing Traefik already used ports 80 and 443 | Avoided replacing the existing reverse proxy with a conflicting host-networked Tengine setup. |
| Detector communication | Checked Docker overlay network connectivity and detector availability. |
| TCP communication errors | Reviewed plugin and detector logs and investigated connection failures. |
| Incorrect detector testing method | Identified that the plugin uses the T1K protocol rather than an ordinary HTTP request. |
| WAF blocking not initially confirmed | Repeated controlled tests and checked HTTP responses and SafeLine events. |
| Management dashboard access | Used an SSH local port-forwarding tunnel. |

This troubleshooting process helped validate the complete request-inspection path rather than relying only on container status or a successful TCP connection.

## 12. Final Project Outcome

The SafeLine WAF integration with Traefik was successfully validated through controlled application traffic and security tests.

### Completed Work

- Deployed and operated the SafeLine detector service.
- Integrated the SafeLine Traefik plugin.
- Configured SafeLine middleware.
- Connected Traefik and the detector through Docker overlay networking.
- Maintained the existing Traefik-based HTTPS routing.
- Accessed the management dashboard through a local SSH tunnel.
- Validated normal application requests.
- Validated SQL injection request blocking.
- Validated XSS request blocking.
- Confirmed the XSS security event in the SafeLine dashboard.
- Reviewed service logs and checked detector communication stability.

### Key Technical Learnings

Through this project, I gained practical experience in:

- Web Application Firewall deployment and integration.
- Reverse-proxy middleware configuration.
- Docker Swarm networking.
- Internal container-to-container communication.
- TCP-based service integration.
- HTTPS routing.
- SSH port forwarding.
- Security testing and HTTP response analysis.
- Container log investigation and troubleshooting.

## 13. Repository Structure

\`\`\`text
safeline-waf-traefik-integration/
│
├── README.md
│
├── docs/
│   ├── architecture.md
│   ├── deployment-overview.md
│   └── testing-and-validation.md
│
├── diagrams/
│   └── architecture.png
│
└── screenshots/
    ├── safeline-dashboard.png
    ├── traefik-integration.png
    ├── normal-request-test.png
    ├── sqli-block-test.png
    └── xss-block-test.png
\`\`\`

The supporting documentation and screenshots can be added as the project evidence is prepared.

## 14. Security and Privacy

This repository is intended to be a sanitized technical case study.

It does not include:

- Production credentials or access tokens.
- Private server IP addresses.
- Internal infrastructure hostnames.
- Customer or application data.
- Production environment files.
- Unredacted logs or sensitive event information.

Deployment-specific configuration values have been intentionally excluded.

## 15. Disclaimer

This project demonstrates a practical SafeLine WAF and Traefik integration in a controlled environment.

The documented results reflect the specific tests performed during implementation. A Web Application Firewall is one layer of application security and should be combined with secure application development, regular updates, access controls, monitoring, and additional security testing.

---

**Project Focus:** Cloud Infrastructure | Docker | Docker Swarm | Traefik | Web Application Security | SafeLine WAF
