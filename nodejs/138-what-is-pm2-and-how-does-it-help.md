# 138. What is PM2 and how does it help?

PM2 is a process manager commonly used for Node.js applications. It starts, stops, restarts and monitors processes, can restart crashed applications and provides log access. Cluster mode can launch multiple Node processes across available CPU cores and distribute incoming connections. Graceful reloads help reduce downtime when the application correctly handles shutdown and readiness. PM2 can also configure startup on system reboot and save process lists. An ecosystem configuration helps manage application names, instance counts and environment settings. PM2 improves process management but does not replace application health checks, monitoring, secure configuration or infrastructure redundancy.

## Example

```bash
pm2 start app.js --name api -i max
pm2 logs api
pm2 monit
pm2 save
```
