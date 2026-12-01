README_CIERRE.md

# JAMG ∅ VCT — Carpeta de Cierre y Evidencias Técnicas

- **Repositorio / Proyecto:** `jamg-vct-os` / `jamg-vct-ia`
- **Titular / NIT:** `ICCOL046755065003001` (`0092824263`) · NIT `1045668717 - 4`
- **Principio Rector:** `JAMG — HUMAN ETHICS FIRST`
- **Estado de Gobernanza:** `DEMO` · `MONITOR_ONLY` · `SETTLEMENT: LOCKED` · `PRODUCTION: DISABLED` · `HUMAN_OVERSIGHT: REQUIRED` · `actionExecuted: false`

---

## 1. Estructura del Paquete de Cierre

| Archivo / Carpeta | Descripción | Rol en el Cierre |
| :--- | :--- | :--- |
| `palomar_audit_module.py` | Módulo de verificación SAT (`Glucose3`/`DPLL`), relajación LP (HiGHS) e ILP/MILP (HiGHS) | Exporta `palomar_benchmark.csv` y `palomar_benchmark_audit.json` |
| `test_palomar_audit_module.py` | Pruebas unitarias (`unittest`) del módulo PHP y de las banderas de gobernanza | Valida insatisfactibilidad en instancias pequeñas y generación de reportes |
| `pitch_deck_jamg_vct.html` | Presentación ejecutiva de 9 diapositivas con índice accesible y vista de impresión PDF | Documento de posicionamiento y demostración en modo `DEMO` |
| `preparar_activos_visuales.py` | Script de recorte de franjas negras e indexación `SHA-256` de capturas | Genera imágenes limpias en `activos_limpios/` y `activos_manifest.json` |
| `sellar_carpeta_cierre.py` | Generador de manifiesto de integridad (`CIERRE_MANIFEST_SHA256.json`) | Calcula el hash `SHA-256` de todos los artefactos de la carpeta |
| `activos_limpios/` | Capturas recortadas (`img_01_...` a `img_10_...`) e índice `activos_manifest.json` | Evidencia visual estandarizada |
| `salida_audit/` | Reportes generados (`palomar_benchmark.csv` y `palomar_benchmark_audit.json`) | Evidencia de ejecución y auditoría matemática |

---

## 2. Estado de la Matriz Pre-Despliegue (8 Puntos)

1. **Ejecución del servidor / integración Live:** Bucle HTTP nativo (`127.0.0.1:3099`) y `/health` en modo aislado.
2. **Pruebas de red, sockets o firewall:** Bloqueo de escucha externa (`0.0.0.0`) y tráfico restringido a `127.0.0.1`.
3. **Pruebas de base de datos o transacciones ACID:** Simulación de fallos de escritura y detención fail-safe ante alteraciones.
4. **Verificación de firmas ML-DSA-65, KMS/HSM o TSA:** Comprobación de firma post-cuántica y marcas de tiempo certificadas.
5. **Compilación o instalación Android:** Empaquetamiento en contenedor/WebView aislado con autorización humana.
6. **SAST/DAST integral o auditoría de dependencias:** Análisis estático/dinámico y revisión de dependencias vulnerables.
7. **Autenticación, MFA o aprobaciones institucionales:** Confirmación humana explícita antes de registrar o escalar eventos.
8. **Validación regulatoria externa:** Metadatos fiscales (`dian_nit`, hashes de rampas) en esquema de auditoría v1.2.

---

## 3. Comandos de Verificación y Sellado Local

```bash
# 1. Ejecutar pruebas unitarias
python -m unittest test_palomar_audit_module.py -v

# 2. Ejecutar benchmark corto y generar reportes CSV + JSON
python palomar_audit_module.py --min 2 --max 6 --timeout 5 --out-dir ./salida_audit

# 3. Limpiar capturas y generar manifiesto visual
python preparar_activos_visuales.py --src . --out ./activos_limpios

# 4. Generar manifiesto SHA-256 de toda la carpeta de cierre
python sellar_carpeta_cierre.py --dir . --out ./CIERRE_MANIFEST_SHA256.json


---

### 2. `sellar_carpeta_cierre.py`

```python
#!/usr/bin/env python3
"""
Genera un manifiesto SHA-256 de todos los archivos de la carpeta de cierre
en modo de solo lectura (MONITOR_ONLY / DEMO).
"""
from __future__ import annotations

import argparse
from datetime import datetime, timezone
import hashlib
import json
from pathlib import Path
from typing import Any


GOVERNANCE_FLAGS: dict[str, Any] = {
    "environment": "DEMO",
    "settlement": "LOCKED",
    "production": "DISABLED",
    "autonomousAuthorization": False,
    "connectionControl": "MONITOR_ONLY",
    "humanOversight": "REQUIRED",
    "actionExecuted": False,
}


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def generar_sello_carpeta(base_dir: Path, out_file: Path) -> dict[str, Any]:
    archivos: list[dict[str, Any]] = []
    out_resolved = out_file.resolve()

    for path in sorted(base_dir.rglob("*")):
        if not path.is_file():
            continue
        if path.resolve() == out_resolved:
            continue
        rel = path.relative_to(base_dir).as_posix()
        archivos.append(
            {
                "path": rel,
                "size_bytes": path.stat().st_size,
                "sha256": sha256_file(path),
            }
        )

    manifiesto: dict[str, Any] = {
        "schema": "JAMG-VCT-CLOSURE-MANIFEST-1.0",
        "generated_at_utc": datetime.now(timezone.utc).isoformat(),
        "root_directory": str(base_dir.resolve()),
        "total_files": len(archivos),
        "governance": GOVERNANCE_FLAGS,
        "files": archivos,
    }

    out_file.parent.mkdir(parents=True, exist_ok=True)
    out_file.write_text(json.dumps(manifiesto, indent=2, ensure_ascii=False), encoding="utf-8")
    return manifiesto


def main() -> None:
    parser = argparse.ArgumentParser(description="Sella archivos de cierre con hashes SHA-256")
    parser.add_argument("--dir", type=str, default=".", help="Carpeta de cierre a indexar")
    parser.add_argument(
        "--out",
        type=str,
        default="./CIERRE_MANIFEST_SHA256.json",
        help="Ruta del archivo JSON de salida",
    )
    args = parser.parse_args()

    res = generar_sello_carpeta(Path(args.dir), Path(args.out))
    print(f"Archivos indexados: {res['total_files']}")
    print(f"Manifiesto guardado en: {args.out}")


if __name__ == "__main__":
    main()