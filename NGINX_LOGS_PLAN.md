# Plan: Persist Nginx Logs to Host

## Current Issue
- Nginx access and error logs exist only inside the container (`/var/log/nginx/`)
- When the container is removed or recreated, logs are lost
- No way for the host to view historical logs
- Same issue with PHP-FPM logs

## Solution Overview

The plan involves three key changes:

### 1. **Volume Mounts in docker-compose.yml**
Add volume mounts to persist `/var/log/nginx` and `/var/log/php-fpm` to the host:
```yaml
volumes:
  - ./logs/nginx:/var/log/nginx
  - ./logs/php-fpm:/var/log/php-fpm
```

This creates a bridge between container logs and host filesystem at `./logs/`

### 2. **Log Rotation Configuration in Dockerfile**
Add logrotate to automatically manage log file growth:
- Create `/etc/logrotate.d/nginx` to rotate nginx logs daily
- Create `/etc/logrotate.d/php-fpm` to rotate php-fpm logs daily
- Keep 7-14 days of compressed historical logs
- Prevents disk space issues from unbounded log growth

### 3. **Host Directory Setup**
- Create `./logs/nginx/` and `./logs/php-fpm/` directories on host
- Ensure proper permissions (readable by host user)
- Add `./logs/` to `.gitignore` to prevent committing logs

## Detailed Implementation Steps

### Step 1: Update `docker-compose.yml`
Add these volume mounts to the `app` service:
```yaml
volumes:
  - ./logs/nginx:/var/log/nginx
  - ./logs/php-fpm:/var/log/php-fpm
  # ... existing volumes ...
```

### Step 2: Create Logrotate Config Files
Create two new files in the repository:

**`deploy/conf/logrotate.d/nginx`:**
```
/var/log/nginx/*.log {
    daily
    rotate 14
    missingok
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    prerotate
        if [ -d /etc/logrotate.d/httpd-prerotate.d ]; then \
            run-parts /etc/logrotate.d/httpd-prerotate.d; \
        fi
    endscript
    postrotate
        [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
    endscript
}
```

**`deploy/conf/logrotate.d/php-fpm`:**
```
/var/log/php-fpm.log {
    daily
    rotate 7
    missingok
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    postrotate
        /usr/lib/php/php-fpm-checkconf 2>/dev/null || true
        if [ -d /etc/logrotate.d/php-fpm-postrotate.d.d ]; then \
            run-parts /etc/logrotate.d/php-fpm-postrotate.d.d; \
        fi
    endscript
}
```

### Step 3: Update `Dockerfile`
Add these lines to copy logrotate configs (after line ~40, before nginx service setup):
```dockerfile
# Install logrotate for log management
RUN apt-get install -y logrotate

# Copy logrotate configurations
COPY deploy/conf/logrotate.d/* /etc/logrotate.d/
```

### Step 4: Setup Log Directories
Create directories on host:
```bash
mkdir -p logs/nginx logs/php-fpm
chmod 755 logs/nginx logs/php-fpm
```

### Step 5: Update `.gitignore`
Add to `.gitignore`:
```
logs/
```

## Verification Steps

After implementation:

1. **Build and run:**
   ```bash
   docker-compose down
   docker-compose up -d --build
   ```

2. **Generate test logs:**
   ```bash
   curl http://localhost/
   curl http://localhost/api/nonexistent  # Generate error
   ```

3. **Check logs on host:**
   ```bash
   ls -la logs/nginx/
   cat logs/nginx/access.log
   cat logs/nginx/error.log
   ```

4. **Test log rotation (manual):**
   ```bash
   docker-compose exec app logrotate -f /etc/logrotate.d/nginx
   ls -la logs/nginx/  # Should see rotated files
   ```

5. **Restart container and verify persistence:**
   ```bash
   docker-compose restart
   cat logs/nginx/access.log  # Logs should still exist
   ```

## Benefits

✅ **Persistence** - Logs survive container removal/recreation  
✅ **Host Access** - Easily view logs from host filesystem  
✅ **Automation** - Daily rotation prevents disk space issues  
✅ **History** - Keep 7-14 days of compressed logs for analysis  
✅ **Monitoring** - Can use log aggregation tools to watch logs  
✅ **Debugging** - Full access to nginx & PHP-FPM logs for troubleshooting  

## Alternative: Docker Logging Driver

As an optional supplement, configure Docker's logging driver in `docker-compose.yml`:
```yaml
app:
  services:
    app:
      logging:
        driver: "json-file"
        options:
          max-size: "50m"
          max-file: "5"
          labels: "app=sonar-customerportal"
```

This provides an additional layer of log retention through Docker's logging system (accessible via `docker logs`).

## Files Modified

| File | Changes |
|------|---------|
| `docker-compose.yml` | Add volume mounts for logs |
| `Dockerfile` | Install logrotate, copy configs |
| `deploy/conf/logrotate.d/nginx` | NEW - Nginx rotation config |
| `deploy/conf/logrotate.d/php-fpm` | NEW - PHP-FPM rotation config |
| `.gitignore` | Add logs/ directory |
| `logs/nginx/` | NEW - Directory for nginx logs |
| `logs/php-fpm/` | NEW - Directory for PHP-FPM logs |
