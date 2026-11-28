# AKS Deploy App — Podinfo

Despliegue didáctico de [Podinfo](https://github.com/stefanprodan/podinfo) en un clúster AKS existente mediante manifiestos Kubernetes y GitHub Actions.

La práctica demuestra Deployments, réplicas, probes, Service de tipo LoadBalancer, CI/CD y estrategia RollingUpdate. **No se construyen imágenes ni se necesita un Container Registry propio.**

## Arquitectura

- Imagen pública inicial: `stefanprodan/podinfo:6.7.1`
- Réplicas: 2 (ajustadas para la capacidad del nodo del laboratorio)
- Estrategia: `RollingUpdate`, `maxSurge: 1`, `maxUnavailable: 0`
- Exposición: Service `LoadBalancer`, puerto 80 hacia el puerto 9898 del contenedor
- Namespace: `demo-fabian`
- Pipeline: GitHub Actions en cada push a `main` que cambie `k8s/**` o el workflow; también puede iniciarse manualmente.

## Archivos

```text
.github/workflows/deploy.yml
k8s/namespace.yml
k8s/deployment.yml
k8s/service.yml
README.md
```

## Requisitos previos

1. Un clúster AKS existente y accesible.
2. Azure CLI instalado para la configuración inicial.
3. Permisos para crear/asignar una identidad de servicio y asignarle acceso al clúster.
4. En GitHub, Actions habilitado para el repositorio.

## 1. Configurar autenticación para GitHub Actions

El workflow utiliza un Service Principal con secreto, no OIDC. Crea una identidad de servicio en Microsoft Entra ID y guarda las credenciales en GitHub como un Actions Secret llamado `AZURE_CREDENTIALS`.

Ejemplo para crear el Service Principal (requiere permisos para registrar aplicaciones y asignar roles):

```bash
az ad sp create-for-rbac \
  --name "sp-github-aks-deploy-app" \
  --role Contributor \
  --scopes "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/<RESOURCE_GROUP>"
```

El comando devuelve un JSON con los campos `appId`, `displayName`, `password` y `tenant`. El workflow los transforma automáticamente al formato que necesita `azure/login@v2`, por lo que puedes guardar el JSON original sin renombrar sus propiedades:

```json
{
  "appId": "<appId>",
  "displayName": "sp-github-aks-deploy-app",
  "password": "<password>",
  "tenant": "<tenant>"
}
```

Guarda el JSON completo como **Settings → Secrets and variables → Actions → New repository secret → `AZURE_CREDENTIALS`**. No incluyas `subscriptionId` en este secreto: se configura como variable de repositorio. No subas el secreto al repositorio ni lo pegues en logs.

> **Permisos AKS:** el rol Contributor sobre el Resource Group permite gestionar recursos Azure dentro de ese alcance, pero no concede por sí solo permisos Kubernetes. El workflow utiliza credenciales administrativas locales de AKS (`admin: "true"`), por lo que las cuentas locales deben estar habilitadas y la identidad debe poder obtener las credenciales administrativas. Si están deshabilitadas, hay que adaptar el flujo a Microsoft Entra ID y `kubelogin`; no las habilites sin revisar la política de seguridad de tu entorno.

## 2. Configurar variables del repositorio

En **Settings → Secrets and variables → Actions → Variables**, crea estas tres variables de repositorio:

| Variable | Valor |
|---|---|
| `AZURE_SUBSCRIPTION_ID` | ID de la suscripción de Azure que contiene el clúster |
| `AZURE_RESOURCE_GROUP` | Resource Group donde está AKS |
| `AKS_CLUSTER_NAME` | Nombre del clúster AKS |

Puedes obtener la suscripción activa con `az account show --query id -o tsv`. El workflow usa `AZURE_SUBSCRIPTION_ID` junto con los campos del secreto `AZURE_CREDENTIALS` para iniciar sesión.

El Service Principal debe autenticarse en la suscripción que contiene el clúster. Si la política de tu entorno exige un rol específico para leer las credenciales de AKS, asígnalo en el alcance adecuado.

## 3. Ejecutar el pipeline

Haz push a `main` después de configurar las credenciales. También puedes ir a **Actions → Deploy Podinfo to AKS → Run workflow**.

El pipeline valida los YAML, inicia sesión en Azure, obtiene el contexto de AKS, aplica los manifiestos y espera a que el Deployment esté disponible.

## 4. Obtener la IP pública

```bash
kubectl get service podinfo-fabian -n demo-fabian --watch
```

Cuando `EXTERNAL-IP` deje de mostrar `<pending>`, abre `http://<EXTERNAL-IP>` en el navegador. El aprovisionamiento de la IP puede tardar algunos minutos y depende de la configuración de red, cuotas y permisos de Azure.

## 5. Observar las réplicas y el rollout

```bash
kubectl get pods -n demo-fabian -w
kubectl rollout status deployment/podinfo-fabian -n demo-fabian
kubectl rollout history deployment/podinfo-fabian -n demo-fabian
kubectl get deployment,service -n demo-fabian
```

## 6. Demostrar RollingUpdate

1. Abre `k8s/deployment.yml`.
2. Cambia `stefanprodan/podinfo:6.7.1` por otro tag publicado y válido de Podinfo, por ejemplo `6.8.0`.
3. Confirma que el tag exista en [Docker Hub](https://hub.docker.com/r/stefanprodan/podinfo/tags) antes de hacer push.
4. Haz commit y push a `main`.
5. Observa el pipeline y, en otra terminal, ejecuta `kubectl get pods -n demo-fabian -w`.
6. Comprueba el resultado con `kubectl rollout status deployment/podinfo-fabian -n demo-fabian`.

El Deployment usa `maxUnavailable: 0` y `maxSurge: 1`: Kubernetes intenta mantener las dos réplicas disponibles mientras crea una réplica adicional para sustituir gradualmente las anteriores. Esto reduce interrupciones, pero no garantiza disponibilidad absoluta ante todos los fallos.

## Limpieza

Para borrar únicamente los recursos de esta práctica:

```bash
kubectl delete namespace demo-fabian
```

Esto elimina la aplicación y el Service LoadBalancer creado para ella. No elimina el clúster AKS.
