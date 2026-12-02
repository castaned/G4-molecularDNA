---
layout: default
title: Daño de protones frente al LET
---

# Daño en ADN de protones en función del LET

[Volver a la receta de protones](protons.md)

Referencia: Shin et al., Cancers 2021, 13, 4940, figuras 3 y 4 y tabla 3
(https://doi.org/10.3390/cancers13194940).

## 1. Preparar un barrido piloto en YUCA

Antes del barrido, completa la preparación inicial y la compilación descritas
al inicio de la [receta de protones](protons.md). Ejecuta los bloques en Bash en YUCA.

Usa una campaña independiente por energía. La receta sirve para comprobar el
análisis con 100 primarios por punto; amplía la estadística según la precisión de DSB.
**Actualiza el repositorio antes de copiar el bloque del barrido.** En YUCA, ejecuta:

```bash
cd ~/G4-molecularDNA && git pull --ff-only
```

Continúa cuando el comando termine correctamente. Si ves
`ERROR: 'max_concurrent'`, tu copia de `scripts/campaign.py` es anterior al cambio
que hizo opcional ese campo. Actualiza el repositorio y vuelve a ejecutar el bloque
completo desde `BASE=...` para preparar el barrido en una carpeta nueva.

Ahora prepara el barrido:

```bash
source env/setup.sh
PROJECT=p067  # Usa una cuenta Slurm autorizada para tu usuario.
BASE="runs/proton-let-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BASE"
for E in 1 2 5 10 20; do
  python3 - "$E" "$BASE" "$PROJECT" <<'PY'
import json
from pathlib import Path
import sys

energy, base = int(sys.argv[1]), Path(sys.argv[2])
cfg = json.loads(Path("config/protons.json").read_text())
cfg.update(name=f"proton-let-{energy}mev", energies=[energy],
           events_per_job=10, replicas=10, seed_base=200000 + 1000 * energy)
cfg["resources"].update(account=sys.argv[3], memory="10G", cpus=1)
cfg["resources"].pop("max_concurrent", None)
(base / f"proton-{energy}mev.json").write_text(json.dumps(cfg, indent=2))
PY
  [[ $? -eq 0 ]] || break
  RUN="$BASE/proton-${E}mev"
  python3 scripts/campaign.py prepare "$BASE/proton-${E}mev.json" "$RUN" &&
  python3 scripts/campaign.py submit "$RUN" --dry-run || break
done
```

Comprueba que aparezcan `--account` con tu proyecto, `--mem=10G` y `--array=0-9`.
El bloque anterior usa `--dry-run` y solo muestra los comandos. Para enviar
los cinco arrays, ejecuta este bloque en la misma terminal:

~~~bash
if [[ -n "${BASE:-}" ]] && ls "$BASE"/proton-{1,2,5,10,20}mev/manifest.json >/dev/null; then
  for E in 1 2 5 10 20; do
    [[ -f "$BASE/proton-${E}mev/submission.json" ]] && continue
    python3 scripts/campaign.py submit "$BASE/proton-${E}mev" || break
  done
else
  echo "Define BASE con la ruta del barrido que contiene los cinco manifiestos."
fi
~~~

Si abriste otra terminal, vuelve a `~/G4-molecularDNA`, carga
`source env/setup.sh` y usa `ls -dt runs/proton-let-*/` para encontrar la
ruta real que debes asignar a `BASE`. Cada envío correcto imprime
`Enviada campaña:` y el ID del array. Guarda los cinco IDs y consulta la
cola con `squeue -r -u "$USER"`. Si Slurm devuelve `Invalid account or
account/partition combination`, corrige `PROJECT` y vuelve a preparar el
barrido en una carpeta nueva. La cuenta se guarda en cada manifiesto.

## 2. Validar y analizar cada energía

Consulta los cinco IDs que devolvió el envío:

```bash
read -r -p 'IDs de los cinco arrays, separados por comas: ' IDS
sacct -X -j "$IDS" --format=JobID%25,JobName%30,State%20,ExitCode
```

Antes de combinar, verifica que las 50 tareas estén en `COMPLETED` con código
`0:0`. Si alguna falla, revisa el archivo `.err` de esa energía en `logs/`.
Desde la raíz del repositorio, con `BASE` apuntando al barrido correcto:

```bash
for E in 1 2 5 10 20; do
  RUN="$BASE/proton-${E}mev"
  INPUTS=("$RUN"/task_0000{0..9}/molecular-dna_t0.root)
  ls "${INPUTS[@]}" >/dev/null &&
  hadd -f "$RUN/combined.root" "${INPUTS[@]}" &&
  root -l -b -q "analysis/inspect_output.C(\"$RUN/combined.root\",100)" || break
done
```

Debes obtener cinco archivos `combined.root` y ver
`tuples/primary_source: 100 filas` para cada energía. `hadd -f` reemplaza
el combinado si repites el paso. Conserva los ROOT individuales y los manifiestos.

## 3. Qué se grafica

El barrido de referencia usa los valores de LET en agua de PSTAR del paso 4.
La dosis se calcula a partir de la energía depositada en el volumen de análisis
y su masa.

Para cada condición, divide la suma de los conteos por la dosis acumulada y
por el contenido de ADN en Gbp. La razón SSB/DSB usa los conteos de la misma
condición. Si DSB es cero, deja la razón sin valor. Para estimar intervalos,
remuestrea réplicas completas y recalcula el cociente con sus dosis y conteos.
Amplía el número de réplicas si los DSB son demasiado escasos para estimar
una incertidumbre útil.

| Gráfica | Datos por punto |
| --- | --- |
| Tipo figura 3 | Roturas de hebra **elementales** totales, directas e indirectas, en Gy⁻¹ Gbp⁻¹ |
| Tipo figura 4 | Rendimientos de SSB y DSB clasificados, en Gy⁻¹ Gbp⁻¹, y razón SSB/DSB |

Para la figura 3, valida en el árbol de daño cómo identificar roturas de
hebra elementales, incluidas las que forman parte de un DSB. Documenta cómo
tratas una rotura con contribución de ambos mecanismos. Los totales de SSB
que imprime la macro corresponden a categorías de daño.

## 4. Exportar a CSV y graficar con PyROOT

Desde la raíz del repositorio, define `BASE` con la carpeta de tu barrido.
Para reproducir el eje horizontal del barrido de referencia, usa el poder
de frenado electrónico de protones en agua líquida a la energía inicial.
Los valores de [NIST PSTAR](https://physics.nist.gov/PhysRefData/Star/Text/PSTAR.html)
se convierten a keV/µm multiplicando por 0.1 (densidad de 1 g/cm³).

```bash
cat > "$BASE/proton_let_inputs.csv" <<'CSV'
energy_mev,let_kev_um,let_source,root_file
1,26.06,NIST PSTAR electronic stopping power in liquid water,proton-1mev/combined.root
2,15.85,NIST PSTAR electronic stopping power in liquid water,proton-2mev/combined.root
5,7.906,NIST PSTAR electronic stopping power in liquid water,proton-5mev/combined.root
10,4.564,NIST PSTAR electronic stopping power in liquid water,proton-10mev/combined.root
20,2.605,NIST PSTAR electronic stopping power in liquid water,proton-20mev/combined.root
CSV
```

Estos LET son valores de referencia en agua. Para compararlos con el artículo,
registra que el artículo usa ICRP 90. El script requiere al menos dos energías.

```bash
source env/setup.sh
ROOT_LIB="$(root-config --libdir)"
PYTHONPATH="$ROOT_LIB${PYTHONPATH:+:$PYTHONPATH}" /usr/bin/python3 -c \
  'import ROOT; ROOT.gROOT.SetBatch(True); print("PyROOT listo:", ROOT.gROOT.GetVersion(), ROOT.TGraph().GetN() == 0)' &&
PYTHONPATH="$ROOT_LIB${PYTHONPATH:+:$PYTHONPATH}" /usr/bin/python3 \
  scripts/plot_proton_let.py "$BASE/proton_let_inputs.csv" "$BASE/plots_let"
```

En YUCA se comprobó `PyROOT listo: 6.24/08 True` con `/usr/bin/python3`
(Python 3.9). El `python3` de Spack (3.11) no es compatible con esta
instalación de PyROOT.

La macro existente extrae de cada ROOT el número de primarios, la dosis y
los conteos clasificados. El script consolida los puntos en `proton_let.csv`
y genera `proton_damage_vs_let.png` y `.pdf` con PyROOT. Esta versión
produce tres paneles de valores centrales en `$BASE/plots_let/`: SSB, DSB y
SSB/DSB. Las líneas unen los marcadores en orden creciente de LET. Cuando DSB es cero, la razón queda vacía en el CSV y se omite del panel.
La figura 3 requiere validar por separado el conteo elemental descrito arriba.

## 5. Resultado de referencia en YUCA

![Tres paneles de SSB, DSB y SSB/DSB frente al LET en agua](assets/images/proton-let-reference.png)

Barrido piloto de protones a 1, 2, 5, 10 y 20 MeV, con 100 primarios por energía. Las líneas unen los puntos de la simulación en orden creciente de LET.
