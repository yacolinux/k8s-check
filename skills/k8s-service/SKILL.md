# Skill: Servicio no responde / 502-503

## Descripción
Diagnóstico de servicios Kubernetes que no reciben tráfico o retornan errores.

## Pasos

```bash
# 1. Verificar que los endpoints del servicio están poblados
kubectl get endpoints <service> -n <namespace>

# 2. Si está vacío, comparar el selector del Service con los labels de los pods
kubectl get service <service> -n <namespace> -o yaml | grep -A5 selector
kubectl get pods -n <namespace> --show-labels

# 3. Verificar que el pod escucha en el puerto correcto
kubectl exec -it <pod> -n <namespace> -- ss -tlnp

# 4. Revisar el Ingress si aplica
kubectl describe ingress -n <namespace>
```

## Criterio clave

Si `kubectl get endpoints` devuelve `<none>`, el selector del Service no coincide
con los labels de los pods. Es el problema más frecuente.

## Causas comunes

- **Selector de Service incorrecto** → verificar que `spec.selector` coincide con los labels del pod
- **Puerto del target incorrecto** → el pod escucha en un puerto distinto al declarado en `spec.ports[].targetPort`
- **Ingress mal configurado** → revisar `spec.rules` y el secreto TLS asociado
- **NetworkPolicy bloqueando tráfico** → verificar políticas que afecten al namespace
