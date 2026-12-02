## Using the GitHub Container Registry Image

The public workshop image on GitHub Container Registry (`ghcr.io/jobschepens/brms-workshop:working`) can usually be pulled without logging in. If you encounter anonymous rate limits or network restrictions, authenticating with a GitHub Personal Access Token (PAT) raises your pull limit.

### 1. Create a Personal Access Token (PAT)

A PAT is a secure password alternative that you can create specifically for this purpose.

1.  **Navigate to GitHub Settings:** Go to your GitHub **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**.
2.  **Generate a New Token:**
    *   Click **Generate new token**.
    *   Give it a descriptive **Note** (e.g., `brms-ws-docker-pull`).
    *   Set an **Expiration** date (e.g., 30 days).
    *   Under **Select scopes**, check the box for `read:packages`. This is the only permission needed.
    *   Click **Generate token**.
3.  **Copy the Token:** **Immediately copy the token** and save it somewhere safe. You will not be able to see it again after you leave the page.

### 2. Log in with Docker

Now, use the token you just created to log in from your terminal.

1.  **Store the token in a variable** (this prevents it from being saved in your shell history):
    ```bash
    export CR_PAT=YOUR_TOKEN_HERE
    ```

2.  **Log in securely:** This command pipes your token to the `docker login` command.
    ```bash
    echo $CR_PAT | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
    ```
    If successful, you'll see a `Login Succeeded` message.

### 3. Pull and Run the Image

Now that you're authenticated, you can pull and run the image just like any other.

```bash
# Pull the latest image
docker pull ghcr.io/jobschepens/brms-workshop:working

# Run the container
docker run -d \
  -p 127.0.0.1:8787:8787 \
  -e PASSWORD=workshop \
  --shm-size=2g \
  -v "$(pwd)/materials:/home/rstudio/workshop/materials" \
  -v "$(pwd)/results:/home/rstudio/workshop/results" \
  ghcr.io/jobschepens/brms-workshop:working
```

You can now access RStudio at `http://localhost:8787` (login: `rstudio` / `workshop`).
