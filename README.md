# NX119-DIRAC-RAMA-D

**Proyecto: Ruta Rama D hacia Elemento 119 (Ununennium) vía Oganesson Anión**

## Objetivo
Cálculos relativistas con DIRAC24 en WSL2 (PowerShell frontend) para determinar EA(Og) y validar Rama B → Rama D (captura protónica).

## Estructura
- `nx_atomic.py` - Orquestador CLI ZKP
- `inputs/` - Archivos .inp y .mol
- `scripts/` - Setup WSL2 + DIRAC
- `docs/` - Documentación ZKP y know-how summaries (NO incluir documentos confidenciales completos)
- `outputs/` - Resultados y logs

## Instalación WSL2 + DIRAC24

1. En PowerShell (Admin):
   ```powershell
   wsl --install -d Ubuntu-24.04
   ```
2. Actualizar Ubuntu y dependencias.
3. Compilar/instalar DIRAC24 (ver docs/DIRAC24_setup.md)

**Importante**: El know-how completo (Depósito Notarial) es CONFIDENCIAL y NO se sube al repo público. Solo summaries.