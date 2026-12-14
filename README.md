# Seguridad de la cadena de suministro – ROS 2 Jazzy

Práctica DevSecOps in Autonomous Systems
Imagen evaluada: `tiryoh/ros2-desktop-vnc:jazzy`
Código fuente: fork de [Tiryoh/docker-ros2-desktop-vnc](https://github.com/Tiryoh/docker-ros2-desktop-vnc), commit `30abe98`

## Herramientas

| Herramienta | Versión |
|---|---|
| Trivy | 0.77.0 |
| Syft | 1.57.2 |
| Grype | 0.122.1 |

- Los comandos se ejecutan desde la raíz de este repositorio. `FORK` es la ruta al clon del fork y `IMAGE` el digest de `01-identificar-imagen/image-digest.txt`.
---

## 1. Identificar la imagen
- Digest: `sha256:feff11fe938fd963919e2f722ab747812f59e81b36223bb781eda69bc3305cb4`
- La etiqueta OCI `org.opencontainers.image.revision` coincide con el commit del fork (afirmación del autor, no verificable).
- El Dockerfile usa `FROM ubuntu:noble-20260410`: base fijada por tag, no por digest.

## 2. Vulnerabilidades con Trivy 
| CRITICAL | HIGH | MEDIUM | LOW |
|---|---|---|---|
| 41 | 517 | 5.871 | 1.414 |

- 39 CRITICAL y 469 HIGH están en `linux-libc-dev` (cabeceras del kernel): no se ejecutan en un contenedor → riesgo no alcanzable.
- HIGH reales con parche: `dbus` (CVE-2026-143951) y `glibc` (CVE-2026-136270).
- `ipp-usb`: binario Go antiguo (82 CVEs), innecesario en un robot.
- Secreto: clave `ssl-cert-snakeoil.key` generada en el build, compartida por todas las copias de la imagen.

## 3. SBOM y Grype
| Critical | High | Medium | Low | Negligible |
|---|---|---|---|---|
| 97 | 514 | 15.731 | 392 | 469 |

Diferencias con Trivy:
- Grype ignora `linux-libc-dev` por defecto (confirma que no es alcanzable).
- Sus Critical están en binarios Go (`snapd`, `gosu`…) y paquetes Python instalados por apt (posibles falsos positivos por backports de Ubuntu).
- En paquetes deb coinciden en un 98 %.

## 4. Comparar inventarios y actualizar una dependencia

**Fuente vs imagen:**
El SBOM del repositorio casi no tiene componentes: los paquetes se instalan con `apt-get` durante el build. Hay que generar el SBOM del artefacto construido.

**Actualización de la imagen base** (rama `update-base-image` del fork):

```diff
-FROM ubuntu:noble-20260410
+FROM ubuntu:noble-20261120.1@sha256:168a88cc61bdd95c8f871e3903d4e0a525e340c2b28a70dadd6d1503ecc7c391
```

Resultado (Grype, misma base de datos):

| | Critical | High | Medium | Low | Total |
|---|---|---|---|---|---|
| v1 | 97 | 530 | 16.309 | 393 | 17.853 |
| v2 | 97 | 514 | 15.873 | 383 | 17.391 |

- 130 paquetes cambiaron de versión; `dbus` y `glibc` pasan a las versiones con parche y Trivy confirma que sus CVEs desaparecen.
- Los Critical no cambian: están en binarios Go y paquetes Python.
- El build no es reproducible: una línea cambiada actualizó 130 paquetes.
- Comparar escaneos exige la misma base de datos: v1 pasó de 514 a 530 HIGH en 4 días sin cambiar.
- El Dockerfile guarda una contraseña en `ENV PASSWD` (visible con `docker image inspect`).

## 5. Firmar el SBOM
- SBOM de la imagen (`03-sbom-grype/sbom.json`) firmado con Cosign mediante un par de claves; la firma se registró en Rekor.
- Verificación con `cosign.pub`: `Verified OK` (exit 0).
- La firma prueba que el SBOM no cambió y quién lo firmó

## 6. Detectar manipulación
- Copia del SBOM con una línea añadida, verificada con la firma original.
- Resultado: `invalid signature` (exit ≠ 0). Cualquier cambio en el contenido invalida la firma.

```bash
 cosign verify-blob --key ../05-firma-sbom/cosign.pub --bundle ../05-firma-sbom/sbom.bundle.json sbom-modified.json 2>&1 | tee verificacion-fallida.txt
 ```
## 8. Artefacto ROS 2 mínimo
- Repositorio público de prueba: [EdwinCacuango/supply-chain-demo](https://github.com/EdwinCacuango/supply-chain-demo), con [`robot_node.py`](https://github.com/EdwinCacuango/supply-chain-demo/blob/main/robot_node.py) (nodo ROS 2 mínimo de la diapositiva).


## 9–10. Workflow de build y proveniencia
- Workflow: [`.github/workflows/provenance.yml`](https://github.com/EdwinCacuango/supply-chain-demo/blob/main/.github/workflows/provenance.yml): ejecución manual (`workflow_dispatch`), permisos mínimos (`contents: read`, `id-token: write`, `attestations: write`), empaquetado de `robot_node.py` en `robot-demo.tar.gz`, attestation con `attest-build-provenance` y subida del artefacto.
- Versiones de Actions actualizadas respecto al enunciado (`checkout@v7`, `attest-build-provenance@v4`, `upload-artifact@v7`): GitHub retiró Node 20 de sus runners en septiembre de 2026.


## 11. Verificar la proveniencia
- Ejecución del workflow: [run 49314727451](https://github.com/EdwinCacuango/supply-chain-demo/actions/runs/49314727451); attestations del repositorio: [Attestations](https://github.com/EdwinCacuango/supply-chain-demo/attestations).
- Artefacto `robot-demo.tar.gz` (sha256 `1faa77ae…`), incluido en `11-verificar-proveniencia/`.
- `gh attestation verify` con `--repo` y `--signer-workflow`: `Verification succeeded` (SLSA v1, emisor OIDC de GitHub Actions, workflow `provenance.yml@refs/heads/main`).
- El commit de la attestation ([`9e135da`](https://github.com/EdwinCacuango/supply-chain-demo/commit/9e135da82adc93f957028f0e0a4bdb66173c0628)) coincide con el último commit del repositorio.
- Copia modificada (sha256 `20507a5a…`): sin attestation en GitHub (HTTP 404) → la verificación falla (exit 1).

## 12. Gate de vulnerabilidades
- Imagen candidata: `ros2-vnc-local:jazzy-v2`. SBOM e informe generados antes del gate (evidencia aunque falle).
- Gate estricto (`--severity HIGH,CRITICAL --exit-code 1`): exit 1 → `BLOQUEADO`; la etapa de despliegue no se ejecuta.
- La política estricta bloquea por CVEs no alcanzables o sin parche (`linux-libc-dev`); es ilustrativa, no un umbral universal.
