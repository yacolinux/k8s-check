# Skill: ImagePullBackOff / ErrImagePull

## Descripción
Diagnóstico de pods que no pueden descargar su imagen de contenedor.

## Pasos

```bash
# Ver eventos del pod — buscar la sección Events al final
kubectl describe pod <pod> -n <namespace>

# Verificar el imagePullSecret asociado al deployment
kubectl get deployment <name> -n <namespace> -o jsonpath='{.spec.template.spec.imagePullSecrets}'

# Inspeccionar el secret de credenciales del registry
kubectl get secret <secret-name> -n <namespace>
```

## Causas comunes

- **Tag de imagen inexistente** → verificar el tag en el registry correspondiente
- **Credenciales del registry expiradas** → rotar el ImagePullSecret
- **Rate limit de Docker Hub** → esperar o configurar un mirror privado
- **Nombre de imagen incorrecto** → verificar `image:` en el spec del deployment
