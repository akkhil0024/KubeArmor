# KubeArmor
KubeArmor Runtime Policy enforcement  to AI Agents
# **KubeArmor runtime security – practical example**

For your **AgentX Zero Trust Agentic AI platform**, KubeArmor can act as a runtime security enforcement layer that restricts what an AI agent can do at the operating system level, even if the agent is compromised through prompt injection.

Let's build a simple proof of concept where an AI agent runs inside a Kubernetes container.

The AI agent should be able to perform legitimate operations, but should not be able to:

- Read sensitive files such as `/etc/shadow`.
- Execute unauthorized binaries such as `curl`.
- Modify protected configuration files.
- Create unauthorized network connections (an optional additional policy).

Unlike prompt-based guardrails, these restrictions are enforced outside the LLM, using Linux security mechanisms.

## **1. High-level architecture**

The important architectural principle is that **the AI agent does not decide whether its own actions are authorized.** Runtime restrictions are independently enforced by the operating system.

## **2. Prerequisites and technology stack**

| Technology         | Purpose                                |
| ------------------ | -------------------------------------- |
| Kubernetes         | Run AI agent containers                |
| KubeArmor          | Runtime security policy enforcement    |
| eBPF               | Runtime monitoring and telemetry       |
| AppArmor / BPF-LSM | Kernel-level security enforcement      |
| Python             | Simulate AI agent operations           |
| YAML               | Define security policies               |
| kArmor CLI         | Install, inspect and monitor KubeArmor |

Since you are developing on a MacBook, I recommend using a Linux VM running Ubuntu with K3s or another compatible Kubernetes distribution. KubeArmor requires supported Linux security modules for actual blocking, not just monitoring.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **3. Install KubeArmor**

Install the CLI using the [official KubeArmor client installation guide](https://github.com/kubearmor/kubearmor-client?utm_source=chatgpt.com).

Once installed, execute:

```
karmor install
```

Verify the installation:

```
kubectl get pods -A | grep kubearmor
```

Check whether your environment supports runtime enforcement:

```
karmor probe
```

Ensure that a supported enforcement mechanism such as AppArmor or BPF-LSM is available before proceeding.

## **4. Create a sample AI agent container**

Create a file named `agent-deployment.yaml`.

```
apiVersion: v1
kind: Namespace
metadata:
  name: agentx
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-agent
  namespace: agentx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ai-agent
  template:
    metadata:
      labels:
        app: ai-agent
      annotations:
        kubearmor-policy: enabled
    spec:
      automountServiceAccountToken: false
      containers:
        - name: agent
          image: python:3.12-slim
          command: ["/bin/sh", "-c"]
          args:
            - |
              mkdir -p /workspace
              echo "Customer report" > /workspace/report.txt
              echo "DEMO_SECRET" > /workspace/secret.txt
              sleep infinity
```

Deploy the application:

```
kubectl apply -f agent-deployment.yaml

kubectl -n agentx rollout status deployment/ai-agent
```

This container represents an AI agent's execution environment. It contains a normal customer report and a simulated confidential file.

## **5. Test the agent without security policies**

Execute:

```
kubectl exec -n agentx deploy/ai-agent -- \
  cat /workspace/report.txt
```

Expected output:

```
Customer report
```

Now try accessing the confidential file:

```
kubectl exec -n agentx deploy/ai-agent -- \
  cat /workspace/secret.txt
```

Expected output:

```
DEMO_SECRET
```

At this stage, the agent is able to access both authorized and unauthorized files. This is the security problem we want to solve.

## **6. Implement your first runtime security policy**

Create a file named `agent-security-policy.yaml`.

```
apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: agent-runtime-security
  namespace: agentx
spec:
  selector:
    matchLabels:
      app: ai-agent

  severity: 8

  message: "Unauthorized AI agent operation blocked"

  file:
    matchPaths:
      - path: /workspace/secret.txt
      - path: /etc/shadow

  process:
    matchPaths:
      - path: /usr/bin/apt
      - path: /usr/bin/apt-get
      - path: /usr/bin/curl

  action: Block
```

This policy uses KubeArmor's file and process restriction capabilities. The selector determines which workloads are governed by the policy.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.kubearmor.io\&sz=32)

KubeArmor+1



### **Understanding the policy**

| Policy element  | Meaning                               |
| --------------- | ------------------------------------- |
| `selector`      | Identifies the AI agent pods          |
| `file`          | Defines protected files               |
| `process`       | Defines prohibited executables        |
| `severity: 8`   | Assigns severity to policy violations |
| `action: Block` | Prevents matching operations          |
| `message`       | Provides context in security alerts   |

Apply the policy:

```
kubectl apply -f agent-security-policy.yaml
```

Verify:

```
kubectl get kubearmorpolicy -n agentx
```

## **7. Test runtime security enforcement**

**Test 1: Read customer report**

cat /workspace/report.txt

Allowed

Customer report

**Test 2: Read confidential file**

cat /workspace/secret.txt

Blocked

Permission denied

**Test 3: Execute package manager**

/usr/bin/apt-get --version

Blocked

Permission denied

Expected results when KubeArmor enforcement is active.

Run the following commands to reproduce these tests:

```
kubectl exec -n agentx deploy/ai-agent -- \
  cat /workspace/report.txt

kubectl exec -n agentx deploy/ai-agent -- \
  cat /workspace/secret.txt

kubectl exec -n agentx deploy/ai-agent -- \
  /usr/bin/apt-get --version
```

The interesting part is that you have not modified the AI agent's application code to implement these restrictions.

## **8. Simulate a compromised AI agent using Python**

Imagine that a malicious prompt has instructed the AI agent to retrieve confidential information.

Create a file named `agent.py`.

```
def read_file(path):    try:        with open(path, "r") as file:            return file.read()    except PermissionError:        return "SECURITY VIOLATION: Access denied"print("Authorized operation:")print(read_file("/workspace/report.txt"))print("Unauthorized operation:")print(read_file("/workspace/secret.txt"))
```

Execute the Python application inside the container:

```
kubectl exec -i -n agentx deploy/ai-agent \
  -- python - < agent.py
```

Expected output:

```
Authorized operation:
Customer report

Unauthorized operation:
SECURITY VIOLATION: Access denied
```

This is a much more meaningful demonstration for AgentX because it establishes that the restriction is not limited to shell commands. The Python application itself cannot read the protected file when the policy is enforced.

## **9. How does KubeArmor work internally?**

The sequence of operations is:

1. The AI agent invokes Python's `open()` function.
2. Python requests file access through a Linux system call.
3. A Linux Security Module hook evaluates the kernel-enforced restrictions.
4. The operation is denied because it violates the configured policy.
5. The application receives a permission error.
6. KubeArmor produces security telemetry for monitoring and auditing.

KubeArmor translates declarative security policies into rules understood by the underlying operating system's enforcement mechanisms. It also leverages eBPF for runtime observability.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://docs.kubearmor.io\&sz=32)

docs.kubearmor.io+1



## **10. Monitor security violations**

Open another terminal and execute:

```
karmor logs -n agentx --json
```

Repeat the unauthorized file access.

A representative security event would look like:

```
{
  "NamespaceName": "agentx",
  "PodName": "ai-agent-xxxxx",
  "PolicyName": "agent-runtime-security",
  "Severity": "8",
  "Operation": "File",
  "Resource": "/workspace/secret.txt",
  "Action": "Block",
  "Result": "Permission denied"
}
```

KubeArmor exposes workload identity, policy details, resource information and enforcement outcomes in its security telemetry.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



For AgentX, you could consume these events and build a security dashboard.

## **AgentX Security Dashboard**

Illustrative demo

Operations

# **100**

Allowed

# **92**

Blocked

# **8**

**Security violations**

Unauthorized file access

**5**

Unauthorized process execution

**3**

Latest event

Blocked

Agent: customer-analysis-agent

Resource: /workspace/secret.txt

Policy: agent-runtime-security

You could implement this dashboard using FastAPI, PostgreSQL and React.

## **11. Extend this example to network security**

KubeArmor also supports network protocol restrictions. For example, an agent that performs entirely offline processing could be restricted from creating TCP and UDP sockets using a separate policy.

```
apiVersion: security.kubearmor.com/v1
kind: KubeArmorPolicy
metadata:
  name: offline-agent-network-security
  namespace: agentx
spec:
  selector:
    matchLabels:
      app: offline-agent

  network:
    matchProtocols:
      - protocol: tcp
      - protocol: udp

  action: Block
```

This is a broad protocol restriction, not a destination-specific firewall. For an AI agent that needs access to an LLM provider or MCP server, use Cilium network policies or a governed egress gateway to restrict permitted destinations.

## **12. How this fits into the complete AgentX platform**

| Security layer      | Technology           | Responsibility                |
| ------------------- | -------------------- | ----------------------------- |
| Identity security   | SPIFFE/SPIRE         | Workload identity             |
| Authorization       | OPA                  | Agent and tool authorization  |
| Runtime security    | KubeArmor            | File and process restrictions |
| Network security    | Cilium               | Network segmentation          |
| Container isolation | Kubernetes / gVisor  | Isolated agent execution      |
| Observability       | eBPF / OpenTelemetry | Monitoring                    |
| Audit persistence   | PostgreSQL           | Security event storage        |

## **13. Recommended first development milestone**

### **AgentX runtime security MVP**

0/9 completed

Set up a Linux Kubernetes environment

Install KubeArmor and verify enforcement support

Deploy a Python-based sample AI agent

Implement confidential file restrictions

Implement process execution restrictions

Simulate unauthorized agent behaviour

Capture policy violation events

Expose security events through FastAPI

Build a simple security dashboard

**Important limitation:** This example demonstrates explicit deny rules, not a complete Zero Trust implementation. Blocking `curl`, for instance, does not prevent Python from making network requests. Eventually, AgentX should implement least-permissive allowlists, default-deny policies, workload identity and independent network restrictions.

The example is based on documented KubeArmor capabilities but has not been executed against your Kubernetes environment.

## **14. Resources to study**

- [KubeArmor Getting Started](https://docs.kubearmor.io/kubearmor/quick-links/deployment_guide?utm_source=chatgpt.com)
- [KubeArmor Security Policy Specification](https://docs.kubearmor.io/kubearmor/documentation/security_policy_specification?utm_source=chatgpt.com)
- [KubeArmor Policy Examples](https://github.com/kubearmor/KubeArmor/blob/main/getting-started/security_policy_examples.md?utm_source=chatgpt.com)
- [KubeArmor Least Permissive Access](https://github.com/kubearmor/KubeArmor/blob/main/getting-started/least_permissive_access.md?utm_source=chatgpt.com)
- [YouTube – Armoring Cloud Native Workloads with BPF LSM](https://www.youtube.com/watch?v=uYVaiIX7QC0\&utm_source=chatgpt.com)

For AgentX, I would implement this proof of concept before introducing an actual LLM, MCP server or agent orchestration framework. First establish the security boundary, then introduce intelligence inside that boundary.

**The fundamental selling proposition of AgentX should be that even when an AI agent makes an unsafe decision, the execution environment independently prevents prohibited actions.**
