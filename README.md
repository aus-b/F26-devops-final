# URL Shortener Deployment


Proof of the passed curl tests is located in the test-proof directory. It includes text files of all the terminal output of the 5 curl tests, each having passed.

SSH usernames and ip adresses have been redacted.

## Docker: Build and Run

Clone the repository.

Build the image:
docker build -t url-shortener .

Run the container:
docker run -d --name url-shortener -p 3000:3000 url-shortener

## Ansible Configuration

Install the required `community.docker` collection:
ansible-galaxy collection install community.docker

Configure `inventory.ini` with your VM's external IP, SSH username, and private key path:
[webservers]
<GCP_VM_EXTERNAL_IP> ansible_user=<YOUR_SSH_USER> ansible_ssh_private_key_file=~/.ssh/<YOUR_KEY>

## Execute the Playbook

Push all changes to GitHub, then run:

ansible-playbook -i inventory.ini deploy.yml

## Verify with `curl`

SSH into the Google Cloud VM and run the following five tests:

1. curl -i http://localhost:3000/

Expected Result:
An HTTP '200 OK' response
HTML conbtaining the application's frontend

2. curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'

Expected result:
HTTP `201 Created` when submitting a URL that has not been
shortened previously. Your generated identifier and base URL may differ from the example.

3. curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com"}'

Expected result:
- HTTP `200 OK`.
- The same shortened URL returned by the previous request.
- The `existing` property is `true`.

4. curl -i http://localhost:3000/<id> | replace `<id>` with the ID from Test 2

Expected response headers:
```http
HTTP/1.1 302 Found
Location: https://example.com/
```
The `Location` header identifies the website to which the application redirects
users. You do not need to follow the redirect to verify it.

5. curl -i -X POST http://localhost:3000/api/shorten \
  -H 'Content-Type: application/json' \

Expected result:
HTTP `400 Bad Request` and a JSON error message.

## LLM Usage Disclosure

Gemini was used to generate the initial templates for the `Dockerfile`, `.dockerignore`, `inventory.ini`, `deploy.yml`, and `README.md`, and to help troubleshoot setup errors. I also used it to ensure there was no sensitive data in the repo before submission.


