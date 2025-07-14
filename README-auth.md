# Authentication Configuration

## Making Cognito Optional

To disable Cognito authentication, set `ENABLE_AUTH = False` in `docker_app/config_file.py`.

## With Authentication (Default)

1. Set `ENABLE_AUTH = True` in `docker_app/config_file.py`
2. Install auth dependencies: `pip install -r docker_app/requirements-auth.txt`
3. Deploy with `cdk deploy`
4. Create users in Cognito User Pool via AWS Console
5. Access app via CloudFront URL and login

## Without Authentication

1. Set `ENABLE_AUTH = False` in `docker_app/config_file.py`
2. Deploy with `cdk deploy`
3. Access app directly via CloudFront URL (no login required)

## Local Development

For local testing without authentication:
```bash
cd docker_app
export ENABLE_AUTH=False
streamlit run app.py --server.port 8080
```