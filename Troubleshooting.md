## 🔧 Troubleshooting

### Common Issues

#### Pod Startup Issues
```bash
# Check pod status and events
kubectl get pods -n myapp
kubectl describe pod <pod-name> -n myapp
kubectl logs <pod-name> -n myapp

# Check resource constraints
kubectl top pods -n myapp
kubectl describe nodes
```

#### Database Connection Issues
```bash
# Test database connectivity
kubectl exec -it -n myapp deployment/postgres-db -- pg_isready -U postgres

# Check database logs
kubectl logs -n myapp deployment/postgres-db

# Verify service endpoints
kubectl get endpoints -n myapp
```

#### Storage Issues
```bash
# Check PVC status
kubectl get pvc -n myapp
kubectl describe pvc postgres-pvc -n myapp

# Check storage class
kubectl get storageclass
```

#### Network Issues
```bash
# Test service connectivity
kubectl exec -it -n myapp deployment/backend -- curl http://postgres-service:5432

# Check service configuration
kubectl get svc -n myapp
kubectl describe svc backend-service -n myapp
```

#### Performance Issues
```bash
# Monitor resource usage
kubectl top pods -n myapp
kubectl top nodes

# Check application metrics
kubectl port-forward -n myapp service/backend-service 8008:8008
curl http://localhost:8008/api/health
```