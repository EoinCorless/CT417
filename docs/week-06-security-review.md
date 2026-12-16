# Week 6 - Security Review

## Scope

- Revision reviewed: b96bf13d28a0164b728493e90e149ca5b11e2880 (PR #9)

- Runtime/deployment assumption: Being used locally, not deployed to real users.

- Source scope: Java application and security config.

- Image/component scope: packaged JAR and Ubuntu runtime image.

- Explicit exclusions: Pen testing, dependency upgrades, architecture 
	restructuring, no features changed, no registry/cloud/multi-container work.

- Baseline verification: JDK 11, 169 passing tests, successful Docker
  build and HTTP 200 returning 10 owners.

## Security workflow

- Workflow: github/workflows/security.yml

- SAST tool/version: Semgrep 1.176.0 using 60 Java rules.

- SCA/image tool/version: Trivy 0.74.0, configured for HIGH and CRITICAL findings.

- Semgrep scanned 82 Java files and reported zero findings.

- Trivy reported zero HIGH/CRITICAL package findings and java
  components found 141 (107 HIGH and 34 CRITICAL)

- Normal CI passed.

- Initial Actions run:
  https://github.com/EoinCorless/CT417/actions/runs/49885205552

- Successful scans establish that the configured analysis
  completed, not that the application is free of vulnerabilities.

## Inherited security configuration

- Two alternative security configs (DisableSecurityConfig & BasicAuthenticationConfig)

- application.properties line 36 sets petclinic.security.enable=false.

- DisableSecurityConfig is active by default, using permitAll() and disabling CSRF protection.

- BasicAuthenticationConfig enables authentication and method-level security when selected.

- No other EnableGlobalMethodSecurity declaration was found.

- The unauthenticated owners endpoint returned HTTP 200, supporting this configuration assessment.

## Finding 1: Logback CVE-2023-6378

- Source or tool: Trivy, HIGH severity.
- Exact evidence: logback-classic and logback-core version 1.2.3.
- Fixed version for this CVE: 1.2.13 in the 1.2.x release line.
- Classification: affected component versions confirmed.
- Exposure / reachability: The vulnerability requires Logback receiver functionality.
- Risk: Denial of service if the affected receiver becomes reachable.
- Uncertainty: Dynamic or external receiver configuration was not tested.
- Decision: Acceptable for restricted (i.e non-public) deployment
- Rationale: affected libraries are present, but receiver reachability
  was not established.
- Action: Retain console-only logging
- Retest: no dependency change made, no scanner finding removal claimed.


## Finding 2: Jackson Core CVE-2025-52999

- Source or tool: Trivy, HIGH severity.
- Exact evidence: jackson-core version 2.9.8 confirmed in BOOT-INF/lib.
- Fixed version for this CVE: 2.15.0.
- Classification: affected component version confirmed

- Exposure / reachability: OwnerRestController.java lines 90 and 106 and other REST
  controllers accept request bodies.
- Risk: May cause a stack overflow and disrupt request processing.
- Uncertainty: Actual exploitability was not tested.
- Decision: Defer dependency upgrade.
- Rationale: Anupgrade to Jackson 2.15 may introduce compatibility
  uncertainty (such as with Spring Boot)
- Action: Restrict deployment exposure and require a dependency
  upgrade before accepting public traffic.
- Retest: no dependency change made, the residual finding remains.


## Finding 3: Tomcat CVE-2020-1938

- Source or tool: Trivy, CRITICAL severity.
- Exact evidence: tomcat-embed-core version 9.0.19 confirmed in BOOT-INF/lib.
- Fixed version for this CVE: 9.0.31 in the 9.0.x release line.
- Classification: affected component version confirmed
- Exposure / reachability: The AJP connector. Startup logs show the HTTP connector 
  on port 9966, and the published application route was HTTP.
- Risk: Unauthorized file access if AJP functionality is enabled and reachable.
- Uncertainty:No active network testing was conducted.
- Decision: Acceptable for restricted (i.e non-public) deployment
- Action: Do not enable or expose AJP and avoid wider deployment.
- Retest: no dependency change made, no scanner finding removal claimed.
