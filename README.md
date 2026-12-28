# Event-driven CSR demo

A curl POST reaches an AAP 2.6 Basic Event Stream. The rulebook launches **CSR Demo** with a list of DNS names. The first job creates a Jira Cloud Task. The second signs a fresh CSR and uploads it and an encrypted PKCS#8 private key to that task.

Use disposable keys and a restricted demo project. Anyone who can download a key can try passwords offline. Keep the passphrase separate from Jira. A reused key will be attached for every accepted request while configured. Restrict stream access and template editing accordingly.

## 1. Prepare Jira Cloud

Use a company-managed project (example key DEMO) with attachments enabled. Grant the service account Browse Projects, Create Issues and Create Attachments. Make Task available with Summary and Labels on its create screen and no additional required fields. Use an account email and an API token compatible with your site URL.

Create a Kanban board from a saved filter with this JQL and share the filter with viewers.

```jql
project = DEMO AND labels = "eda-csr" ORDER BY Rank ASC
```

Map the initial Task status to a visible column such as To Do. Check the backlog and board sub-filter if a task doesn't appear. Board membership follows the filter and status mapping automatically.

## 2. Prepare AAP

Publish this folder as the root of a Git repository accessible to AAP. Sync it as a controller project under Automation Execution and as an Automation Decisions project. Use the same revision. The rulebook assumes organization **Default**. Update rulebooks/csr.yml if yours differs.

Use a controller execution environment with ansible-core 2.19 or newer, Python cryptography and community.crypto 3.5.0. The collection is pinned in collections/requirements.yml for project sync. Bake it into the image if collection downloads are disabled. Older core releases lack [multipart_encoding](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/uri_module.html) and may upload base64 instead of PEM. Allow HTTPS to Jira and install the necessary CA trust.

## 3. Create two custom credential types

Under Automation Execution, open Infrastructure → Credential Types as an administrator. Create each type using the separate input and injector YAML below. Then create one credential instance of each type under Credentials. Grant the template administrator Use access.

### Jira Cloud Demo

Input configuration

```yaml
fields:
  - {id: jira_url, label: Jira HTTPS site URL, type: string}
  - {id: jira_project, label: Project key, type: string}
  - {id: jira_email, label: Account email, type: string}
  - {id: jira_token, label: API token, type: string, secret: true}
required: [jira_url, jira_project, jira_email, jira_token]
```

Injector configuration

```yaml
env:
  JIRA_URL: "{{ jira_url }}"
  JIRA_PROJECT: "{{ jira_project }}"
  JIRA_EMAIL: "{{ jira_email }}"
  JIRA_TOKEN: "{{ jira_token }}"
```

Use a trusted URL like https://example.atlassian.net without a trailing slash and the uppercase project key.

### CSR Encryption

Input configuration

```yaml
fields:
  - {id: output_password, label: Output passphrase, type: string, secret: true}
  - {id: previous_key, label: Previous PEM key, type: string, secret: true, multiline: true}
  - {id: previous_password, label: Previous passphrase, type: string, secret: true}
required: [output_password]
```

Injector configuration

```yaml
env:
  CSR_PASSWORD: "{{ output_password }}"
  CSR_PREVIOUS_KEY: "{{ previous_key | default('') }}"
  CSR_PREVIOUS_PASSWORD: "{{ previous_password | default('') }}"
```

Set a strong random output passphrase of at least 16 characters. Leave both optional fields blank to generate a new RSA-3072 key on each run. To demonstrate reuse, create a second credential instance, paste the entire previous PEM including delimiters, supply its old passphrase if encrypted and choose a new output passphrase. Swap the credential on job 2 and rerun curl. A bad key or wrong old password fails the job. No secret belongs in extra variables or the event.

## 4. Configure the two jobs and workflow

Create a demo inventory with localhost and host variable `ansible_connection: local`. Create two Run job templates using that inventory, the controller project and the execution environment above. Leave fact caching and privilege escalation off.

| Job template | Playbook | Credentials |
| --- | --- | --- |
| Open CSR task | playbooks/open.yml | Jira Cloud Demo |
| Attach CSR and key | playbooks/attach.yml | Jira Cloud Demo and CSR Encryption |

Create the workflow job template **CSR Demo** in Default. Enable **Prompt on launch** for Variables on the workflow so EDA can pass `csr_hosts`. Leave job variables unset. In the visualizer make Open CSR task the start node and connect its **On Success** edge to Attach CSR and key. Save. Workflow variables propagate to both nodes. Job 1 publishes `csr_issue_key` via set_stats for job 2. Never predefine that variable.

Test from the workflow launch screen with `{"csr_hosts":["web01.example.org","www.example.org"]}`. Expect one task and two attachments.

## 5. Activate EDA

1. In Automation Decisions create a **Basic Event Stream** credential with a dedicated username and password. Create an event stream named CSR intake using that credential. Keep the standard payload envelope, leave header forwarding empty and copy the generated HTTPS URL.
2. Configure a controller access credential for the activation using the AAP gateway URL and an OAuth token with write scope from a service account with Execute on CSR Demo. Use the Red Hat Ansible Automation Platform credential type. Use a decision environment with ansible-rulebook and ansible.eda.
3. Create a rulebook activation using the synced Decisions project, csr.yml, that decision environment and the controller credential. Enable event streams and map **CSR requests** to **CSR intake**. This replaces the webhook source. No public port 5000 is needed. Enable the activation and wait for Running.
4. Run this from a terminal. Curl will prompt for the stream password.

```bash
STREAM_URL='https://replace-with-generated-stream-url'
curl --fail-with-body --user csr-demo \
  -H 'Content-Type: application/json' \
  --data '{"action":"request_csr","hostnames":["web01.example.org","www.example.org"]}' \
  "$STREAM_URL"
```

Replace csr-demo with the stream username. Use 1–20 ASCII DNS names. The first (maximum 64 characters) becomes the common name and all become SANs. The rule passes only hostnames. A successful POST confirms intake. Follow the stream counter, rule audit, workflow nodes and Jira board to verify completion. If the rule misses, inspect a sample event for event.payload.hostnames and check the source mapping.

## 6. Verify downloaded attachments

```bash
openssl req -in web01.example.org.csr.pem -verify -noout -text
openssl req -in web01.example.org.csr.pem -pubkey -noout | openssl sha256
openssl pkey -in web01.example.org.key.pem -pubout | openssl sha256
```

Enter the output passphrase when prompted. Check the signature, SANs and matching public key digests. A reused key retains its digest. Identical RSA requests may have identical bytes even when freshly signed.

Every POST creates another issue. Uploads are separate, so failure can leave a partial ticket. Inspect existing attachments before retrying. Sensitive tasks hide output and the job removes its working directory in an always block. Use ephemeral execution environments in case of hard cancellation. Delete demo attachments and retire demo credentials after use.

See [AAP automation decisions](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/html-single/using_automation_decisions/index), [workflow actions](https://docs.ansible.com/projects/rulebook/en/latest/actions.html#run-workflow-template) and [Jira attachment API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-attachments/).
# eda-jira-csr
# eda-jira-csr
