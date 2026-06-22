# QWEN.md — Kubernetes Cluster Operations

Este archivo es cargado automáticamente por Qwen Code al iniciar en este directorio.
Verificar contexto activo con `/memory show`. Recargar con `/memory refresh`.

---

## Contexto del Cluster

- **Proveedor**: <!-- ej: EKS / GKE / AKS / on-premise -->
- **Versión de Kubernetes**: <!-- ej: 1.29 -->
- **Kubeconfig**: `~/.kube/config` (ya configurado)
- **Contexto activo**: verificar con `kubectl config current-context`
- **Namespaces principales**:
  - `production` — carga de trabajo productiva, máxima precaución
  - `staging` — ambiente de pruebas, cambios más permisivos
  - `monitoring` — Prometheus, Grafana, Alertmanager
  - `infra` — ingress controllers, cert-manager, external-dns

---

## Reglas de Comportamiento

### ✅ Siempre permitido (sin confirmación)
- Listar y describir recursos (`get`, `describe`, `top`, `logs`)
- Ver eventos del cluster (`kubectl get events`)
- Revisar configuraciones de deployments, services, configmaps
- Leer métricas de pods y nodos
- Revisar el estado de PersistentVolumeClaims

### ⚠️ Requiere confirmación explícita antes de ejecutar
- Reiniciar pods (`kubectl rollout restart`)
- Escalar deployments (`kubectl scale`)
- Aplicar cambios de configuración (`kubectl apply`)
- Ejecutar comandos dentro de pods (`kubectl exec`)
- Modificar ConfigMaps o Secrets

### 🚫 Nunca hacer sin aprobación humana explícita por escrito
- `kubectl delete` en namespace `production`
- Cambios en recursos de red (Ingress, NetworkPolicy, Services tipo LoadBalancer)
- Modificar RBAC (ClusterRole, RoleBinding)
- Tocar el namespace `kube-system`
- Drain o cordon de nodos

---

## Comandos de Diagnóstico Estándar

Cuando se pida un diagnóstico general, ejecutar estos comandos en orden:

```bash
# 1. Estado general del cluster
kubectl get nodes -o wide
kubectl top nodes

# 2. Pods con problemas en todos los namespaces
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded

# 3. Eventos recientes (últimos 30 minutos)
kubectl get events -A --sort-by='.lastTimestamp' | tail -40

# 4. Deployments degradados
kubectl get deployments -A | grep -v "READY" | awk '$4 != $3'

# 5. PVCs no enlazados
kubectl get pvc -A | grep -v Bound
```

---

## Runbooks

skills/k8s-crashloop/SKILL.md
skills/k8s-imagepull/SKILL.md
skills/k8s-pending/SKILL.md
skills/k8s-service/SKILL.md
skills/k8s-notready/SKILL.md

---

## Convenciones del Proyecto

- Los deployments siguen el naming: `<servicio>-<componente>` (ej: `api-gateway`, `worker-processor`)
- Los namespaces de aplicación tienen el label `team=<equipo>`
- Todos los secrets sensibles están gestionados por External Secrets Operator
- Los ConfigMaps de configuración de app tienen el sufijo `-config`
- Los rollouts de producción siempre usan estrategia `RollingUpdate` con `maxUnavailable: 0`

---

## Formato de Respuesta Esperado

Cuando diagnostiques un problema, responder siempre con:

1. **Resumen del problema** (1-2 líneas)
2. **Causa raíz identificada**
3. **Comandos ejecutados** y su output relevante
4. **Acción recomendada** — con el comando exacto listo para aprobar
5. **Riesgo estimado**: Bajo / Medio / Alto

Si no podés determinar la causa con certeza, listar las hipótesis en orden de
probabilidad antes de ejecutar más diagnósticos.
