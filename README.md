# oddball-code-challenge-repo-1754877689918

# Coding Challenge

## Problem Description

You are tasked with creating a simplified CI/CD pipeline simulator for a federal DevOps environment. The pipeline should automate key steps including code checkout, build, containerization, deployment to a simulated Kubernetes cluster, and running basic security compliance checks relevant to FedRAMP/ATO review processes.

Your solution should demonstrate your ability to:

- Automate multi-step CI/CD workflows.
- Work with containerization concepts (Docker).
- Simulate deployment orchestration on Kubernetes.
- Enforce simple security compliance checks as part of the pipeline.
- Write clean, maintainable code that could be extended or integrated with real infrastructure tools.

This coding challenge mimics building a core DevOps automation tool that could integrate with GitHub Actions, Jenkins, Terraform, and Kubernetes in a federal environment focused on security and compliance.

---

## Requirements

1. **Pipeline Steps:**
   - **Checkout:** Simulate pulling code from a repository (just a placeholder action).
   - **Build:** Simulate building an application (e.g., compiling or packaging).
   - **Containerize:** Create a Docker image representation.
   - **Deploy:** Simulate deployment to a Kubernetes cluster.
   - **Compliance Check:** Run a basic security compliance check simulating FedRAMP/ATO rules.

2. **Security Compliance Checks** should include:
   - Verifying that the Docker image is tagged with a version.
   - Ensuring that no container runs as root user.
   - Checking that environment variables containing secrets are not exposed.

3. The pipeline should be configurable to accept different application names and versions.

4. Provide logging output at each step to track progress and issues.

5. The code should be modular to allow easy extension (e.g., adding new steps or compliance checks).

---

## Technical Specifications

- Implement the solution in Python 3.
- Use object-oriented principles to model pipeline steps and the pipeline itself.
- The "Docker image" and "Kubernetes cluster" can be simulated with Python classes — no actual Docker or Kubernetes APIs are required.
- Introduce at least one bug in the starter code that the candidate must identify and fix.
- Provide starter code with partial implementation of the pipeline and one compliance check.
- Use standard Python logging for output.
- No external packages required beyond the Python Standard Library.

---

## Starter Code

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class PipelineStep:
    def __init__(self, name):
        self.name = name

    def run(self, context):
        raise NotImplementedError("Each step must implement the run method.")

class CheckoutStep(PipelineStep):
    def run(self, context):
        logger.info(f"Checking out code for {context['app_name']}")
        context['code'] = "some source code"

class BuildStep(PipelineStep):
    def run(self, context):
        logger.info(f"Building application {context['app_name']}")
        # Simulate build output
        context['build_artifact'] = f"{context['app_name']}_build_v{context['version']}"

class DockerImage:
    def __init__(self, name, version, user='root', env_vars=None):
        self.name = name
        self.version = version
        self.user = user
        self.env_vars = env_vars or {}

class ContainerizeStep(PipelineStep):
    def run(self, context):
        logger.info("Containerizing application")
        # BUG: User should default to 'appuser' for security, not 'root'.
        image = DockerImage(
            name=context['app_name'],
            version=context['version'],
            user='root',  # <-- This is the bug candidate should fix
            env_vars=context.get('env_vars', {})
        )
        context['docker_image'] = image

class DeployStep(PipelineStep):
    def run(self, context):
        logger.info("Deploying to Kubernetes cluster")
        # Simulate deployment
        cluster = context.get('cluster', KubernetesCluster())
        cluster.deploy(context['docker_image'])
        context['cluster'] = cluster

class KubernetesCluster:
    def __init__(self):
        self.deployments = []

    def deploy(self, image):
        logger.info(f"Deploying image {image.name}:{image.version} as user {image.user}")
        self.deployments.append(image)

class ComplianceCheckStep(PipelineStep):
    def run(self, context):
        logger.info("Running compliance checks")
        image = context.get('docker_image')
        errors = []

        if not image.version:
            errors.append("Docker image must have a version tag.")

        if image.user == 'root':
            errors.append("Container must not run as root user.")

        for key in image.env_vars:
            if 'SECRET' in key.upper():
                errors.append(f"Environment variable {key} should not be exposed.")

        if errors: