# Skill: Pod en estado Pending

## Descripción
Diagnóstico de pods que no se asignan a ningún nodo.

## Pasos

```bash
# Describir el pod — buscar "FailedScheduling" en la sección Events
kubectl describe pod <pod> -n <namespace>

# Revisar recursos disponibles en los nodos
kubectl top nodes

# Ver taints de los nodos
kubectl describe nodes | grep -A3 Taint

# Verificar PVCs del pod
kubectl get pvc -n <namespace>
```

## Causas comunes

- **Recursos insuficientes** → comparar requests del pod con capacidad libre de nodos
- **NodeSelector o Affinity sin match** → revisar `spec.nodeSelector` y `spec.affinity`
- **Taints sin tolerations** → el pod necesita la toleration correspondiente
- **PVC no enlazado** → el StorageClass o el PV disponible no satisface el claim
