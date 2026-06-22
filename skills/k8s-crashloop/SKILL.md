# Skill: CrashLoopBackOff

## Descripción
Diagnóstico y resolución de pods en estado CrashLoopBackOff.

## Pasos

```bash
# 1. Identificar el pod
kubectl get pods -n <namespace> | grep CrashLoopBackOff

# 2. Ver logs del contenedor actual
kubectl logs <pod> -n <namespace> --tail=100

# 3. Ver logs del contenedor anterior (antes del crash)
kubectl logs <pod> -n <namespace> --previous --tail=100

# 4. Describir el pod para ver eventos y última causa de salida
kubectl describe pod <pod> -n <namespace>
```

## Causas comunes y solución

- **Error de configuración** → revisar variables de entorno en el deployment
- **OOMKilled** → revisar memory limits (`kubectl describe pod` → buscar `Last State: OOMKilled`)
- **Dependencia no disponible** → revisar si el servicio del que depende está levantado
- **Imagen incorrecta** → verificar el tag con `kubectl get deployment <n> -o yaml`

## Criterio de resolución

El pod debe pasar a estado `Running` con `READY 1/1` y mantenerse estable por al menos 2 minutos.
