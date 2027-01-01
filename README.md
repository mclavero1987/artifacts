# artifacts

Repositorio de artefactos generados del propietario. Hoy contiene un único demo autocontenido.

> Ficha de gobierno — change-set `MULTIREPO-GOVERNANCE-001` (auditado 2026-12-31). La fuente transversal es `mclavero1987/enjambre-admin` → `Projects/Repositories.md`.

## 1. Propósito

Estacionar artefactos web generados (demos, pruebas visuales, entregables sueltos) sin el ciclo de vida de una aplicación. El único contenido actual es `cubo-3d.html`, un cubo 3D rotando generado con OpenCode (commit `1c06895`).

## 2. Responsabilidades y límites

- Es un parking de laboratorio, no un producto mantenido.
- No hay backend, datos de usuario ni secretos.
- El repositorio es **público** en GitHub y no incluye archivo `LICENSE`: por defecto rige “todos los derechos reservados” pese a la visibilidad pública. La licencia se define por decisión del propietario.

## 3. Componentes

- `cubo-3d.html` — página única (HTML/CSS/JS en un solo archivo).

## 4. Arquitectura general

Página estática del lado del cliente. Usa Three.js `0.160.0` fijado mediante un import map que apunta al CDN de unpkg; `OrbitControls` para arrastre/zoom y rotación automática. No hay build ni empaquetado.

## 5. Tecnologías y requisitos

- Navegador moderno con soporte de ES modules e import maps.
- Acceso a `https://unpkg.com` para cargar Three.js (dependencia de red en tiempo de ejecución).

## 6. Cómo desarrollar

Editar `cubo-3d.html` directamente. No hay dependencias que instalar.

## 7. Cómo ejecutar

Abrir `cubo-3d.html` en un navegador, o servir la carpeta estáticamente, por ejemplo:

```bash
python3 -m http.server 8080
# abrir http://localhost:8080/cubo-3d.html
```

## 8. Cómo probar

No hay tests automatizados. Validación manual: el cubo renderiza, rota y los controles de órbita responden.

## 9. CI y automatizaciones

Ninguna (sin workflows ni hooks).

## 10. Instrucciones del harness

No hay `AGENTS.md` ni configuración de OpenCode en el repo. El perfil de gobierno es `lab`: trabajar sólo sobre el artefacto; no inferir permisos sobre otros recursos.

## 11. Agentes, skills y MCP relevantes

Ninguno versionado en el repo.

## 12. Seguridad y autonomía

- Perfil `lab`: cambios sobre el artefacto (edición, nuevos demos) pueden seguir flujo normal rama → PR.
- No hay secretos ni superficie de servidor.
- Riesgo conocido: dependencia de CDN (disponibilidad y cadena de suministro). Si el demo pasa a ser duradero, conviene vendorizar Three.js.

## 13. Dependencias

- Three.js `0.160.0` vía `unpkg.com` (sólo en el navegador).

## 14. Documentación ampliada

- Catálogo central y clasificación: `enjambre-admin` → `Projects/Repositories.md` (entrada `artifacts`).
- Si el propietario confirma que fue un demo one-off, el destino recomendado es mantenerlo como archivo de laboratorio; eliminarlo o archivarlo es una decisión suya, no de esta iniciativa.
