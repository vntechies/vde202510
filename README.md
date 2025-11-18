# WordPress + MySQL on Kubernetes (kubeadm)

### 1. Configure Environment
```bash
cp .env.example .env
vim .env  # Edit with your passwords
```

### 2. Deploy
```bash
# Create secrets
./scripts/create-secrets.sh
```

## Environment Variables

Required in `.env`:
- `MYSQL_ROOT_PASSWORD`
- `MYSQL_DATABASE`
- `MYSQL_USER`
- `MYSQL_PASSWORD`
- `WORDPRESS_DB_HOST`
- `WORDPRESS_DB_NAME`
- `WORDPRESS_DB_USER`
- `WORDPRESS_DB_PASSWORD`
