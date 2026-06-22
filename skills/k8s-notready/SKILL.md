# Skill: Nodo en estado NotReady

## Descripción
Diagnóstico de nodos del cluster que no están disponibles para aceptar pods.

## Pasos

```bash
# 1. Ver estado de todos los nodos
kubectl get nodes

# 2. Describir el nodo problemático — buscar Conditions y Events
kubectl describe node <node-name>

# 3. Ver qué pods están corriendo en ese nodo
kubectl get pods -A --field-selector spec.nodeName=<node-name>

# 4. Ver logs del kubelet (requiere acceso SSH al nodo)
journalctl -u kubelet -n 200 --no-pager
```

## Causas comunes

- **Presión de memoria o disco** → ver `MemoryPressure`, `DiskPressure` en `kubectl describe node`
- **Kubelet caído** → revisar el servicio kubelet en el nodo
- **Problemas de red** → el nodo no puede comunicarse con el API server
- **Nodo con cordon** → verificar si está en estado `SchedulingDisabled`

## Acción de mitigación

Antes de cualquier intervención, verificar si hay pods críticos en el nodo con
`kubectl get pods -A --field-selector spec.nodeName=<node-name>` y evaluar
el impacto de drenar el nodo.
