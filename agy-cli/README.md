# Antigravity CLI (`agy-cli`)

Runs the [Antigravity CLI (`agy`)](https://antigravity.google/docs/cli/install)
headless as an AX task. The agent and its tools run inside the task's sandbox,
in its workspace (`/workspace`). Like the other images, it needs an AX runner
volume.

## Example

Store the API key in a Secret in `default` and label it for credential
injection:

```bash
kubectl create secret generic gemini-api-key --from-literal=api-key="$GEMINI_API_KEY"
kubectl label secret gemini-api-key ax.io/credential=true
```

Save as `task.yaml`:

```yaml
apiVersion: ax.io/v1alpha1
kind: Gateway
metadata:
  name: antigravity-gw
  atespace: default
spec:
  egress:
    - https:
        hostnames: ["generativelanguage.googleapis.com"]
        effects:
          replaceHeaders:
            - header: x-goog-api-key
              credentialUri: "ate-secret://k8s.io/default/default/gemini-api-key/api-key"
---
apiVersion: ax.io/v1alpha1
kind: Task
metadata:
  name: antigravity-example
  atespace: default
spec:
  profile:
    # Find the digest at https://github.com/agentexecutor/images/releases
    image: "ghcr.io/agentexecutor/agy-cli@sha256:<digest>"
    resources:
      limits:
        cpu: "2"
        memory: "4Gi"
  gateway:
    name: antigravity-gw
  env:
    - name: GEMINI_API_KEY
      value: placeholder # replaced outside the sandbox by antigravity-gw
  goal:
    text: "Create /workspace/hello.py that prints hello, and run it."
  debug: true # enables `ax ssh`
```

Apply and resume the task, then check its output once it finishes:

```bash
ax apply -f task.yaml
ax resume task antigravity-example
ax ssh antigravity-example -- cat /workspace/.ax/output
ax ssh antigravity-example -- python3 /workspace/hello.py
```

The image pins a specific `agy` release verified by SHA-512 with auto-update
disabled (`AGY_CLI_DISABLE_AUTO_UPDATE=true`), and is rebuilt regularly to pick
up security updates. The Gateway injects the real API key outside the sandbox;
the task only sees a placeholder. The Secret setup is described under
"Injecting credentials" in google/ax's `docs/manifests.md`.

Give the task at least `2Gi` of memory (`4Gi` recommended); the default
`512Mi` is too small for `agy` and its session state.

## Config

`spec.goal.text` is the prompt. Keys in `spec.config` are `agy` CLI flags in
camelCase (`addDir` for `--add-dir`), with two exceptions:

| Key | Type | Description |
| --- | --- | --- |
| `settings` | object | `agy` settings, merged into `--settings`. |
| `outputFile` | string | Extra path to write the answer to. |

The answer is printed and written to `<workspace>/.ax/output`.

| Environment variable | Description |
| --- | --- |
| `GEMINI_API_KEY` | Gemini API key. |
| `AGY_ADC_AUTH` | `true` to use Application Default Credentials and Vertex AI (`GOOGLE_CLOUD_PROJECT`) instead. |
| `GOOGLE_GEMINI_BASE_URL` | Alternative Gemini API endpoint. |

## MCP servers

The Workspace's MCP servers are added to `agy`. They run in the sandbox, so
their endpoints must be reachable from the task.

## Restarts

When `spec.sessionId` is set, the conversation is kept in the workspace, so it
survives suspend and resume, and follow-up turns in the same session continue
it.

## Security

- With an `https` Gateway rule, the API key never enters the sandbox.

## Terms and privacy

This image contains the Google Antigravity CLI, which is proprietary Google
software and is not covered by this project's Apache-2.0 license. Use of it is
subject to the [Google Terms of Service](https://policies.google.com/terms),
the [Google Antigravity Additional Terms](https://antigravity.google/terms),
and the [Google Privacy Policy](https://policies.google.com/privacy).
Antigravity collects interaction data as described in those terms. See
[`NOTICE`](NOTICE) (also included at `/NOTICE` inside the image).
