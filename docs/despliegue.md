# Publicación de la imagen y despliegue

La presentación se despliega con **GitOps**: la gestiona **Flux** en el
clúster `belters` desde el repositorio
[`ibannieto/belters-apps`](https://github.com/ibannieto/belters-apps), fichero
`apps/curso-kolbit/curso-kolbit.yaml`. Está publicada en
**<https://curso.malaleche.xyz>** mediante Gateway API.

> Un `kubectl apply` directo **no sirve**: Flux lo revierte en la siguiente
> reconciliación. Desplegar es **publicar una imagen nueva**: la automatización
> de imágenes de Flux la detecta y la fija en `belters-apps`.

## 1. Publicar la imagen en GHCR (desde el equipo local)

La imagen se construye y se publica con podman desde el portátil, porque los
minutos de GitHub Actions están agotados.

```bash
# Solo una vez: el token de gh necesita permiso para escribir paquetes
gh auth refresh -h github.com -s write:packages

make login            # gh auth token | podman login ghcr.io (repetir si el push da 403)
make image            # ghcr.io/ibannieto/curso-kolbit:<commit>, :main-<commit>-<fecha> y :latest
make push             # se niega si hay cambios sin commitear (FORCE=1 para forzarlo)
```

- **Paquete:** `ghcr.io/ibannieto/curso-kolbit`. Es privado y está vinculado al
  repositorio por la etiqueta OCI `org.opencontainers.image.source`.
- **Tags:** `main-<commit>-<fecha del commit en segundos>` es la que despliega
  Flux (ordenable). El commit corto y `latest` quedan como referencia. En el
  clúster se fija `tag@sha256:digest`.
- **Plataforma:** `linux/amd64`, porque los nodos de Hetzner son x86_64.

## 2. Desplegar (GitOps, automático)

```bash
make deploy           # = make push; Flux lo despliega en unos minutos
make deploy NOW=1     # además fuerza el escaneo y la reconciliación (flux CLI)
make version          # compara el commit local con https://curso.malaleche.xyz/version.json
```

En `belters-apps`, la automatización de imágenes de Flux:

1. `ImageRepository` `flux-system/curso-kolbit` escanea las etiquetas de
   `ghcr.io/ibannieto/curso-kolbit` cada 5 minutos.
2. `ImagePolicy` `flux-system/curso-kolbit` elige la etiqueta
   `main-<commit>-<fecha>` más reciente (por fecha del commit) y su digest.
3. `ImageUpdateAutomation` `flux-system/belters-apps` reescribe la línea
   `image:` marcada de `apps/curso-kolbit/curso-kolbit.yaml` y hace push a
   `main` ("Deploy new application images"). Flux lo aplica y Telegram avisa.

Solo se despliegan las etiquetas `main-*`: una imagen compilada desde otra
rama (`<rama>-<commit>-<fecha>`) se publica pero no se despliega.

Comprobaciones:

```bash
flux get kustomizations
make k8s-status       # Deployment, Pods, Service… e imagen en uso
make k8s-smoke        # port-forward temporal y smoke test
make version
```

### Qué hay en el clúster

La definición vive en `belters-apps` (no en este repositorio):

| Recurso | Detalle |
| --- | --- |
| Namespace `curso-kolbit` | Pod Security `restricted`, Secret de pull `ghcr-pull` (External Secrets) y permiso para colgar rutas del Gateway público |
| Deployment `curso-kolbit` | 2 réplicas, rolling update sin pérdida de disponibilidad, reparto entre nodos, sin token de ServiceAccount, sistema de ficheros de solo lectura |
| Service, PDB y NetworkPolicy | Equivalentes a `k8s/base` de este repositorio |
| HTTPRoute | `curso.malaleche.xyz` en el Gateway `gateway/public` (HTTPS) |

### Retirar la presentación

Se quita la entrada `curso-kolbit` de `clusters/belters/apps.yaml` en
`belters-apps` (su Kustomization de Flux), se hace commit y push, y Flux borra
los recursos (con `prune`).

## 3. Clúster local con kind (lab 18)

`k8s/` contiene la versión didáctica del despliegue: una base de Kustomize y el
overlay `kind`.

```bash
make image
podman save localhost/curso-kolbit:dev -o /tmp/curso-kolbit.tar
kind load image-archive /tmp/curso-kolbit.tar     # con Docker: kind load docker-image curso-kolbit:dev
kubectl apply -k k8s/overlays/kind
kubectl -n curso-kolbit port-forward svc/curso-kolbit 8081:80
```

El componente `k8s/components/httproute` muestra cómo se publicaría con Gateway
API, y se usa como reto en el lab 18.
