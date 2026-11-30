\---

name: plan-batch-runner
description: Fracciona un documento de diseño o plan técnico en bloques atómicos dentro de .plan-tmp/ y genera .plan-tmp/run.sh para ejecutarlos secuencialmente en sesiones aisladas (OpenCode o Claude Code) con verificación de tests y checkpoints de Git.
---

# Plan Batch Runner

Convierte un plan técnico o documento de diseño en una cola de ejecución desatendida, aislada por sesiones y optimizada para ahorrar tokens.

## Cuándo usar esta skill

Cuando el usuario pida preparar, trocear o automatizar la ejecución de un plan de implementación (por ejemplo, una especificación técnica o un documento de diseño) en bloques independientes.

## Paso 1: Preparar `.plan-tmp/` sin ensuciar Git

1. Crea el directorio `.plan-tmp/` en la raíz del repositorio.
2. Añade `.plan-tmp/` a `.git/info/exclude` de forma idempotente (nunca modifiques `.gitignore` para archivos temporales locales):

```bash
   mkdir -p .plan-tmp
   grep -qxF '.plan-tmp/' .git/info/exclude 2>/dev/null || echo '.plan-tmp/' >> .git/info/exclude
   ```

3. Lee `AGENTS.md` o `CLAUDE.md` (si existen en la raíz) para extraer los comandos exactos de test, lint o typecheck del repositorio (rutas de `.venv`, directorios de trabajo, exclusiones del entorno, etc.).

## Paso 2: Fraccionar el plan en bloques atómicos

Divide el plan en **4 a 7 bloques** secuenciales ordenados por dependencia (`esquema/datos` → `núcleo/dominio` → `API/integración` → `UI` → `tests/defensa`). Si el usuario indica que algunos bloques ya están completados, márcalos como hechos y ajusta `START\_FROM` en el script.

Crea un archivo `.plan-tmp/01\_<slug>.md`, `02\_<slug>.md`, etc., por cada bloque. Cada archivo debe ser **100 % autocontenido** e incluir exactamente estas cuatro secciones:

1. **Contexto y restricciones fijas:** invariantes del diseño que no pueden romperse (unidades, tipos, compatibilidad, decisiones cerradas).
2. **Reglas de ahorro de contexto:**

   * Lee SOLO rangos de ±40 líneas alrededor de cada `archivo:línea` citado. No leas archivos completos ni hagas búsquedas globales salvo que una línea haya cambiado.
   * Ejecuta únicamente los tests indicados en este bloque.
   * Al terminar, responde solo con los comandos ejecutados y si alguna línea o firma difería del plan.
3. **Tareas del bloque:** lista concreta de cambios con rutas y números de línea aproximados.
4. **Verificación del bloque:** comando exacto de validación rápida (`py\_compile`, `pytest` filtrado, `tsc --noEmit`, etc.).

### Criterio de asignación de modelo por bloque

Clasifica cada bloque en una de estas dos categorías para el script:

* **`STRONG`** (razonamiento alto): lógica crítica, fiscal/financiera, concurrencia, migraciones complejas o suite de defensa/mutación.
* **`FAST`** (económico/rápido): modelos CRUD, serializadores, mapeos repetitivos, plantillas HTML/CSS o cableado de componentes frontend.

## Paso 3: Generar `.plan-tmp/run.sh`

Crea `.plan-tmp/run.sh` con permisos de ejecución (`chmod +x .plan-tmp/run.sh`) usando esta plantilla adaptada a los bloques generados:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Uso:
#   ./.plan-tmp/run.sh                  -> ejecuta con opencode desde START\_FROM
#   RUNNER=claude ./.plan-tmp/run.sh    -> ejecuta con claude code
#   START\_FROM=3 ./.plan-tmp/run.sh     -> reanuda desde el bloque 3

RUNNER="${RUNNER:-opencode}"
START\_FROM="${START\_FROM:-1}"

# Modelos por tier (ajustables por variable de entorno)
if \[ "$RUNNER" = "claude" ]; then
  MODEL\_FAST="${MODEL\_FAST:-sonnet}"
  MODEL\_STRONG="${MODEL\_STRONG:-opus}"
else
  MODEL_FAST="${MODEL_FAST:-opencode-go/deepseek-v4.1-flash}"
  MODEL_STRONG="${MODEL_STRONG:-opencode-go/kimi-k3.1-pro}"
fi

run\_block() {
  local idx="$1"
  local name="$2"
  local tier="$3"
  local prompt\_file="$4"
  local test\_cmd="$5"

  if \[ "$idx" -lt "$START\_FROM" ]; then
    echo ">>> Saltando bloque $idx ($name) \[START\_FROM=$START\_FROM]"
    return 0
  fi

  local model="$MODEL\_FAST"
  \[ "$tier" = "STRONG" ] \&\& model="$MODEL\_STRONG"

  echo "=========================================="
  echo "Bloque $idx: $name | Runner: $RUNNER | Modelo: $model"
  echo "=========================================="

  if \[ "$RUNNER" = "claude" ]; then
    claude -p --dangerously-skip-permissions --model "$model" < "$prompt\_file"
  else
    opencode run --auto --title "plan-$idx: $name" -m "$model" -f "$prompt\_file" \\
      "Implementa estrictamente las tareas del archivo adjunto respetando todas las restricciones."
  fi

  echo "--- Verificando bloque $idx ($name) ---"
  eval "$test\_cmd"

  echo "--- Checkpoint Git: bloque $idx ($name) ---"
  git add -A
  git commit -m "feat(plan): \[$idx] $name" --allow-empty
}

# --- BLOQUES GENERADOS (sustituir por los bloques reales del plan) ---
# run\_block 1 "nombre-bloque" "FAST" ".plan-tmp/01\_bloque.md" "comando\_test"
```

## Paso 4: Resumen final al usuario

Muestra una tabla compacta con:

* Número y nombre de bloque
* Archivo generado en `.plan-tmp/`
* Tier de modelo asignado (`FAST` / `STRONG`)
* Comando de verificación
* Comando exacto para lanzar la cola en segundo plano (por ejemplo, `tmux new -s plan 'START\_FROM=3 ./.plan-tmp/run.sh'`).