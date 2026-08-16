---
title: "Acceso cross-account limitado a EKS con IAM Identity Center"
date: 2026-08-16T11:15:00-03:00
draft: false
author: "Joaquín Gómez"
tags:
  - AWS
  - EKS
  - Kubernetes
  - IAM
  - Seguridad
image: /images/post.jpg
description: "Cómo darle a un usuario de otra cuenta AWS acceso de solo lectura y exec sobre un único namespace de EKS, autenticado por SSO y sin credenciales estáticas."
toc: true
---

El pedido parece simple: alguien de otro equipo necesita entrar a un cluster EKS para ver logs y meterse en un pod a diagnosticar. No tiene que poder tocar nada. Y está en otra cuenta de AWS.

Suena a diez minutos de trabajo. No lo es, por dos razones que no son obvias hasta que chocás con ellas:

1. **Las EKS Access Policies predefinidas de AWS no incluyen la combinación que necesitás.** Hay una de solo lectura (`AmazonEKSViewPolicy`) y hay varias de administración, pero *"leer + hacer exec, sin poder escribir"* no existe como policy lista para usar. Y `exec` es justamente lo que la persona necesita para diagnosticar.
2. **Cuando el usuario viene por IAM Identity Center, el role que hay que autorizar todavía no existe** cuando empezás a configurar. SSO lo crea recién al asignar el permission set, con un nombre que incluye un identificador aleatorio.

Esta guía resuelve las dos cosas. El resultado: un usuario que se loguea por SSO, obtiene credenciales temporales, puede leer y hacer `exec` en un solo namespace, y no puede borrar, escalar, reiniciar ni ver secretos en ningún lado.

## La arquitectura

Son cuatro piezas encadenadas, y ayuda tenerlas claras antes de empezar porque el orden importa:

```
Usuario
  │
  ▼  aws sso login
IAM Identity Center  (cuenta de management)
  Permission Set: EKSMiAppLimitedAccess
  │
  ▼  AssumeRole
AWSReservedSSO_EKSMiAppLimitedAccess_<id>   (cuenta del EKS)
  │
  ▼
EKS Access Entry
  kubernetes-groups: ["miapp-limited-access"]
  │
  ▼
Kubernetes RBAC
  Role en namespace mi-app: get, list, watch + exec + logs
```

La idea clave: **AWS autentica, Kubernetes autoriza**. El Access Entry no otorga permisos — solo traduce "este role de IAM" a "este grupo de Kubernetes". Los permisos reales los define el RBAC, que es donde tenés control fino.

En los ejemplos uso estos valores de referencia:

| Componente | Valor |
|---|---|
| Cuenta de management (Organizations) | `111111111111` |
| Cuenta con el cluster EKS | `222222222222` |
| Cluster | `mi-cluster` |
| Región | `ca-central-1` |
| Namespace destino | `mi-app` |
| Profile admin sobre la cuenta EKS | `admin-eks` |

## Paso 0 — Verificar el authentication mode

Los Access Entries solo funcionan si el cluster está en modo `API` o `API_AND_CONFIG_MAP`. Si está en `CONFIG_MAP` (el modo viejo, con `aws-auth`), hay que migrar primero.

```bash
aws eks describe-cluster --name mi-cluster --region ca-central-1 --query "cluster.accessConfig.authenticationMode" --output text --profile admin-eks
```

Si devuelve `CONFIG_MAP`, migrá a `API_AND_CONFIG_MAP` antes de seguir. Ese modo es aditivo: mantiene el `aws-auth` existente funcionando y habilita los Access Entries en paralelo, así que la migración es segura.

## Paso 1 — El IAM Role puente en la cuenta del EKS

Este role existe por una razón muy acotada: `aws eks update-kubeconfig` necesita poder describir el cluster. Nada más.

Crealo desde la consola en la cuenta del EKS (`222222222222`), con **Trusted entity type: AWS account → Another AWS account**, e ingresá la cuenta de management (`111111111111`). Sin External ID, sin MFA, y **sin ninguna managed policy** en el paso de permisos.

Nombre: `eks-miapp-limited-access`.

Después adjuntale la única policy que necesita:

```bash
aws iam put-role-policy \
  --role-name eks-miapp-limited-access \
  --policy-name EKSDescribeOnly \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["eks:DescribeCluster", "eks:ListClusters"],
        "Resource": "arn:aws:eks:ca-central-1:222222222222:cluster/mi-cluster"
      }
    ]
  }' \
  --profile admin-eks
```

Fijate que el `Resource` apunta a un cluster específico. `eks:ListClusters` no soporta restricción por recurso en todos los casos, pero `DescribeCluster` sí, y acotarlo cuesta nada.

## Paso 2 — El Permission Set en IAM Identity Center

En la cuenta de management, **IAM Identity Center → Permission sets → Create permission set → Custom permission set**. En la pestaña *Inline policy*:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::222222222222:role/eks-miapp-limited-access"
    }
  ]
}
```

Nombre: `EKSMiAppLimitedAccess`. **Session duration: 1 hora** — para acceso de diagnóstico es más que suficiente, y una sesión corta es una de las pocas mitigaciones gratis que existen.

## Paso 3 — Asignar el Permission Set (y recién ahí aparece el role)

Este es el paso que rompe el orden mental de casi todos.

En **IAM Identity Center → AWS accounts**, seleccioná la cuenta `222222222222`, *Assign users or groups*, elegí al usuario y el permission set `EKSMiAppLimitedAccess`.

Recién **después de esta asignación** SSO provisiona un role en la cuenta destino, con un nombre de la forma:

```
AWSReservedSSO_EKSMiAppLimitedAccess_<id-aleatorio>
```

Ese `<id-aleatorio>` no lo elegís vos y no lo podés predecir. Por eso el Access Entry no se puede crear antes: el principal todavía no existe.

Esperá uno o dos minutos y buscá el ARN:

```bash
aws iam list-roles \
  --path-prefix "/aws-reserved/sso.amazonaws.com/" \
  --query "Roles[?contains(RoleName, 'EKSMiAppLimitedAccess')].Arn" \
  --output text \
  --profile admin-eks
```

Vas a obtener algo así:

```
arn:aws:iam::222222222222:role/aws-reserved/sso.amazonaws.com/AWSReservedSSO_EKSMiAppLimitedAccess_a1b2c3d4e5f6
```

> **Ojo con este ARN.** El path es `/aws-reserved/sso.amazonaws.com/` — con guión en `aws-reserved`. Es largo y se corta feo al copiarlo desde documentación o desde una terminal angosta; si el guión se pierde en el copy-paste, el `create-access-entry` falla con un error de principal inválido que no dice nada útil. Copialo siempre desde la salida del comando, nunca a mano.

## Paso 4 — Los Access Entries

Van dos, y esto también sorprende: uno para el role puente y otro para el role de SSO. Ambos apuntan al **mismo grupo de Kubernetes**.

```bash
# Role puente
aws eks create-access-entry \
  --cluster-name mi-cluster \
  --principal-arn arn:aws:iam::222222222222:role/eks-miapp-limited-access \
  --type STANDARD \
  --kubernetes-groups '["miapp-limited-access"]' \
  --region ca-central-1 \
  --profile admin-eks

# Role de SSO (usar el ARN exacto del paso anterior)
aws eks create-access-entry \
  --cluster-name mi-cluster \
  --principal-arn arn:aws:iam::222222222222:role/aws-reserved/sso.amazonaws.com/AWSReservedSSO_EKSMiAppLimitedAccess_a1b2c3d4e5f6 \
  --type STANDARD \
  --kubernetes-groups '["miapp-limited-access"]' \
  --region ca-central-1 \
  --profile admin-eks
```

Verificá que los dos aparezcan:

```bash
aws eks list-access-entries --cluster-name mi-cluster --region ca-central-1 --profile admin-eks
```

Notá que **no estamos asociando ninguna Access Policy** a estas entries. Es deliberado: los permisos vienen del RBAC del próximo paso. Una entry sin policy asociada no otorga nada por sí misma, solo mapea identidad a grupo.

## Paso 5 — El RBAC, que es donde está el valor

Acá se resuelve el problema original. `pods/exec` es un subrecurso aparte de `pods`, con su propio verbo (`create`), lo que permite exactamente lo que ninguna policy predefinida ofrece: **mirar sin tocar, pero poder entrar al contenedor**.

```yaml
# rbac-limited-access.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: mi-app
  name: miapp-limited-access
rules:
  # Pods: ver
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  # Pods: exec — el subrecurso que hace posible todo esto
  - apiGroups: [""]
    resources: ["pods/exec"]
    verbs: ["create"]
  # Logs
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get", "list"]
  # Services, ConfigMaps, Events — solo ver
  - apiGroups: [""]
    resources: ["services", "configmaps", "events"]
    verbs: ["get", "list", "watch"]
  # Deployments y ReplicaSets — solo ver
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
  # Ingress — solo ver
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: mi-app
  name: miapp-limited-access-binding
subjects:
  - kind: Group
    name: miapp-limited-access
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: miapp-limited-access
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rbac-limited-access.yaml
```

Dos decisiones que vale la pena señalar:

**Es un `Role`, no un `ClusterRole`.** Atado a un namespace. El usuario no puede ni listar los namespaces que existen, mucho menos mirar dentro de ellos.

**`secrets` no está en la lista.** Deliberadamente. Es el error más común al armar un rol de "lectura": incluir `secrets` porque técnicamente es lectura. Un usuario que puede leer secrets puede leer las credenciales de la base de datos.

Y una advertencia honesta: **`exec` es un permiso poderoso**. Entrar a un contenedor es entrar al contenedor — se puede leer el filesystem, ver variables de entorno y consumir credenciales que la aplicación tenga montadas. Este RBAC te protege del cluster, no del contenido de los pods a los que das acceso. Si eso importa en tu caso, `exec` no es la herramienta y conviene ir por logs centralizados.

## Paso 6 — Del lado del usuario

Esto es lo que le pasás a la persona. Necesita AWS CLI v2 y `kubectl`.

```bash
aws configure sso
```

| Pregunta | Valor |
|---|---|
| SSO session name | `mi-org` |
| SSO start URL | `https://mi-org.awsapps.com/start` |
| SSO region | la de tu Identity Center (ej. `us-east-1`) |
| Account | `222222222222` |
| Role | `EKSMiAppLimitedAccess` |
| CLI default client Region | `ca-central-1` |
| CLI default output format | `json` |
| CLI profile name | `eks-miapp` |

Después, autenticarse y generar el kubeconfig:

```bash
aws sso login --profile eks-miapp
```

```bash
aws eks update-kubeconfig --name mi-cluster --region ca-central-1 --profile eks-miapp --alias eks-miapp
```

El `update-kubeconfig` se corre una sola vez. El `sso login` hay que repetirlo cuando expire la sesión — con `Session duration` de 1 hora, una vez por jornada de trabajo típicamente.

## Verificar que quedó bien acotado

Un setup de permisos no está terminado hasta que probaste que lo que *no* debe funcionar, efectivamente falla.

Funciona:

```bash
kubectl get pods -n mi-app
kubectl logs -n mi-app deployment/mi-app-deployment --tail=100
kubectl exec -it -n mi-app deployment/mi-app-deployment -- /bin/sh
kubectl get events -n mi-app --sort-by='.lastTimestamp'
```

Falla, y así debe ser:

```bash
kubectl delete pod <nombre> -n mi-app          # pods "xxx" is forbidden
kubectl scale deployment mi-app-deployment --replicas=2 -n mi-app
kubectl rollout restart deployment mi-app-deployment -n mi-app
kubectl get pods -n kube-system                # pods is forbidden
kubectl get secrets -n mi-app                  # secrets is forbidden
```

Corré los cinco. Es el único momento en que vas a tener el entorno fresco para verificarlo.

## Agregar y quitar gente

Acá está el pago de haber armado todo esto en vez de repartir kubeconfigs.

**Agregar un usuario**: IAM Identity Center → la cuenta destino → *Assign users or groups* → elegir la persona → seleccionar `EKSMiAppLimitedAccess` → Submit. Sin roles nuevos, sin access entries nuevos, sin tocar el RBAC. El permission set ya está encadenado a todo lo demás.

**Revocar**: *Remove assignment*. El acceso se corta cuando expira la sesión activa — como máximo, la `Session duration` que configuraste. Otra razón para que sea corta.

Si en vez de usuarios sueltos asignás un **grupo** de Identity Center, el alta y la baja se resuelven en tu directorio y ni siquiera hay que entrar a la consola de AWS. Es lo que haría si esto va a durar.

## Troubleshooting

**`Unable to connect to the server`** — la sesión SSO expiró. `aws sso login --profile eks-miapp`.

**`error: You must be logged in to the server (Unauthorized)`** — el kubeconfig está usando otro contexto o profile. Verificá con `kubectl config use-context eks-miapp` y después `kubectl config view --minify`: en `user.exec.args` tiene que aparecer el profile correcto.

**`An error occurred (AccessDenied) when calling the AssumeRole operation`** — el usuario no tiene el permission set asignado, o la asignación todavía no se propagó.

**El role de SSO no aparece en `list-roles`** — esperá uno o dos minutos después de asignar. El provisionamiento no es instantáneo. Si después de cinco minutos sigue sin aparecer, revisá que la asignación haya quedado efectivamente aplicada en la consola.

**`create-access-entry` rechaza el principal ARN** — casi siempre es el path `/aws-reserved/sso.amazonaws.com/` mal copiado. Ver la advertencia del paso 3.

## Por qué vale la pena el rodeo

Comparado con la alternativa fácil — crear un IAM user, generar access keys y mandarlas por chat — este setup da cuatro cosas:

- **Sin credenciales estáticas.** Nada que rotar, nada que se filtre en un repo, nada que siga funcionando seis meses después de que la persona cambió de equipo.
- **Menor privilegio real**, no aspiracional: un namespace, sin escritura, sin secrets.
- **Auditable.** El `AssumeRole` queda en CloudTrail y cada `exec` en los audit logs de Kubernetes, con la identidad del role SSO.
- **Revocable en un click**, con un techo temporal garantizado por la duración de sesión.

El costo es una tarde de configuración, una sola vez. La persona número dos entra en treinta segundos.
