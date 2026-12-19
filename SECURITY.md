# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for a security problem.

The preferred channel is GitHub's private vulnerability reporting: open the
**Security** tab of the affected repository and choose **Report a
vulnerability**. If that is not available, email
[contact@cardeahq.com](mailto:contact@cardeahq.com) with `SECURITY` in the
subject.

Please include:

- what you found, and the impact you believe it has;
- the repository, version or commit, and configuration involved;
- steps to reproduce, or a proof of concept;
- any suggested fix, if you have one.

## What to expect

- We acknowledge reports within 3 business days.
- We confirm or dispute the finding, and share a remediation plan, within 10
  business days.
- We coordinate disclosure with you. Our default is 90 days, or sooner once a
  fix is released.

We credit reporters in the advisory unless you ask us not to.

## Supported versions

Cardea is pre-1.0: fixes land on `main` and in the latest tagged release only.
Older tags are not patched.

## Scope

In scope: the code in Cardea repositories, including the Gateway's request
pipeline, policy evaluation, PII filtering, tracing and credential handling.

Out of scope: vulnerabilities in third-party LLM providers or their APIs,
issues that require a compromised host or stolen credentials, and social
engineering. Please report those to the affected vendor.

## Safe harbor

We will not pursue or support legal action against researchers who make a good
faith effort to follow this policy, avoid privacy violations and service
disruption, and give us reasonable time to respond before disclosure.
