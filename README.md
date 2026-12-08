# URL Shortener Deployment

Automated deployment of a Node.js URL shortener application to a Google Cloud virtual machine using Docker and Ansible.

## Prerequisites

* **Local / Control Machine:** Ansible, SSH access to the target VM, and the `community.docker` collection.
* **Target VM:** A Debian/Ubuntu-based Google Cloud VM with SSH access and `sudo` privileges.

---

## 1. Building and Running with Docker (Local)

To build the Docker image locally from the repository root:

```bash
docker build -t url-shortener .
```

To run the container on port `3000`:

```bash
docker run -d --name url-shortener -p 3000:3000 url-shortener
```

To stop and remove the container:

```bash
docker stop url-shortener && docker rm url-shortener
```

---

## 2. Ansible Configuration

### Install Required Collections

Install the `community.docker` collection on your Ansible control machine:

```bash
ansible-galaxy collection install community.docker
```

### Configure `inventory.ini`

Update `inventory.ini` in the repository root with your GCP VM's external IP address, SSH username, and path to your private SSH key:

```ini
[webservers]
<GCP_VM_EXTERNAL_IP> ansible_user=<YOUR_SSH_USER> ansible_ssh_private_key_file=~/.ssh/<YOUR_KEY>
```

---

## 3. Executing the Ansible Playbook

Ensure all local changes are committed and pushed to your GitHub repository, then run the playbook from the repository root:

```bash
ansible-playbook -i inventory.ini deploy.yml
```

The playbook will automatically:
1. Install Git, Docker, and `python3-docker`.
2. Start and enable the Docker service.
3. Clone or update the application repository on the VM.
4. Build the Docker image and start (or recreate) the `url-shortener` container on port `3000`.

---

## 4. Verifying the Deployment

SSH into your Google Cloud VM and run the following `curl` commands against `localhost:3000`:

### Test 1: Verify Application Is Running
```bash
curl -i http://localhost:3000/
```
*Expected:* `HTTP/1.1 200 OK` and the HTML frontend.

### Test 2: Create a Shortened URL
```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"[https://example.com](https://example.com)"}'
```
*Expected:* `HTTP/1.1 201 Created` with a JSON response containing `shortUrl` and `"existing": false`.

### Test 3: Verify Duplicate Prevention
Run the same `POST` request again:
```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"[https://example.com](https://example.com)"}'
```
*Expected:* `HTTP/1.1 200 OK` with the same `shortUrl` and `"existing": true`.

### Test 4: Verify Redirection
Replace `<id>` with the identifier returned in Test 2:
```bash
curl -i http://localhost:3000/<id>
```
*Expected:* `HTTP/1.1 302 Found` with `Location: https://example.com/`.

### Test 5: Verify Invalid Input Handling
```bash
curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"not-a-url"}'
```
*Expected:* `HTTP/1.1 400 Bad Request` and a JSON error message.

---

## LLM Usage Disclosure

Google Gemini was used as an assistant during this assignment to:
* Generate initial templates for the `Dockerfile`, `.dockerignore`, `inventory.ini`, `deploy.yml`, and `README.md`.
* Troubleshoot Ansible setup on a local machine/Cloud Shell and resolve workflow issues (such as pushing changes before re-running the playbook).

All generated configurations were reviewed, customized for my repository and GCP VM, and verified by executing `ansible-playbook -i inventory.ini deploy.yml` and running all five `curl` tests directly inside the deployed Google Cloud VM.
