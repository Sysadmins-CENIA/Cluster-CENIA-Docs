# Entornos de Python con uv

[uv](https://docs.astral.sh/uv/) es un gestor de paquetes y entornos de Python. Reemplaza a `pip` y `venv`, es mucho más rápido y **ocupa menos espacio de tu cuota**: cada paquete se guarda una sola vez en tu caché (`~/.cache/uv`) y tus entornos lo enlazan en vez de copiarlo. Si tienes tres entornos con PyTorch, PyTorch ocupa espacio una sola vez.

`uv` ya está instalado en Ahsoka y en todos los nodos de cómputo, no necesitas instalarlo. Puedes comprobarlo con:

```bash
uv --version
```

Tus entornos y la caché de `uv` viven en tu **home**, que es el mismo en todos los nodos. Por eso, un entorno que creas en Ahsoka funciona en cualquier nodo de cómputo.

!!! note "pip y venv siguen funcionando"
    No necesitas migrar nada de lo que ya tienes. `uv` es una alternativa que puedes empezar a usar en tus próximos proyectos.

## Opción 1: igual que con pip, pero más rápido

Si ya trabajas con `venv` y `pip`, solo antepón `uv` a los comandos que conoces:

| Antes (pip + venv)                    | Con uv                                   |
|---------------------------------------|------------------------------------------|
| `python -m venv ~/envs/miproy`        | `uv venv ~/envs/miproy --python 3.12`    |
| `source ~/envs/miproy/bin/activate`   | `source ~/envs/miproy/bin/activate`      |
| `pip install numpy pandas`            | `uv pip install numpy pandas`            |
| `pip install -r requirements.txt`     | `uv pip install -r requirements.txt`     |
| `pip freeze > requirements.txt`       | `uv pip freeze > requirements.txt`       |

Si la versión de Python que pides no está disponible, `uv` la descarga automáticamente a tu home (unos 100 MB por versión).

## Opción 2 (recomendada): proyecto con dependencias fijadas

```bash
uv init miproyecto --python 3.12     # crea la carpeta y su pyproject.toml
cd miproyecto
uv add torch numpy                   # agrega dependencias y genera uv.lock
uv run python train.py               # corre dentro del entorno (.venv) del proyecto
```

El archivo `uv.lock` fija las versiones exactas de todas tus dependencias. Súbelo a git junto con tu código: cualquier compañero (o cualquier nodo) reproduce exactamente el mismo entorno con `uv sync`.

## PyTorch con GPU: NVIDIA (CUDA)

Las GPUs del clúster son NVIDIA, por lo que PyTorch se instala con soporte CUDA:

| Fabricante | Tecnología | Nodos (GPU) |
|------------|------------|-------------|
| NVIDIA     | CUDA       | lascar (A100), ranokau (A100) |

Indica siempre el backend de forma explícita con `--torch-backend`. Así no necesitas estar en un nodo con GPU para instalar (puedes hacerlo desde Ahsoka) y el entorno funciona en todos los nodos con GPU:

```bash
# NVIDIA: cu126 funciona en todas las GPUs NVIDIA del clúster
uv venv ~/envs/miproy-cuda --python 3.12
source ~/envs/miproy-cuda/bin/activate
uv pip install torch torchvision --torch-backend=cu126
```

!!! note "¿Por qué no `--torch-backend=auto`?"
    `auto` detecta el driver del nodo donde instalas, no la GPU donde vas a correr. `cu126` es compatible con todas las GPUs NVIDIA del clúster.

### Proyectos (`uv add`) con PyTorch para NVIDIA

`--torch-backend` solo existe en `uv pip`. En un proyecto (opción 2), indica en tu `pyproject.toml` de dónde sacar PyTorch:

```toml
[[tool.uv.index]]
name = "pytorch-cu126"
url = "https://download.pytorch.org/whl/cu126"
explicit = true

[tool.uv.sources]
torch = [{ index = "pytorch-cu126" }]
torchvision = [{ index = "pytorch-cu126" }]
```

Después agrega las dependencias como siempre: `uv add torch torchvision`.

## Usar uv en un trabajo de SLURM

Prepara el entorno **antes** de enviar el trabajo (en Ahsoka o en una sesión `srun --pty`). En el script solo lo ejecutas:

```bash
#!/bin/bash
#SBATCH --job-name=entrenamiento       # Nombre del trabajo
#SBATCH --partition=cenia         # Partición: varía según tu proyecto (cenia, lascar o ranokau)
#SBATCH --account=default-account # Account: varía según tu proyecto (default-account, latamgpt o project-translator)
#SBATCH --qos=regular             # QoS: varía según tu proyecto (ej. debug, regular, lascar-unlimit o ranokau-unlimit)
#SBATCH --gres=gpu:1                   # 1 GPU
#SBATCH --comment="Entrenamiento del modelo X"  # Breve descripción del experimento
#SBATCH --output=slurm/logs/%x_%j.log  # Log (%x=nombre del trabajo, %j=ID del trabajo)

cd ~/miproyecto
uv run --frozen python train.py        # usa exactamente lo que está en uv.lock
```

!!! note "Partición, account y QoS según tu pertenencia"
    Los valores de `--partition`, `--account` y `--qos` de este ejemplo varían según tu proyecto (LatamGPT, Traductor u otro). Revisa cuáles te corresponden en [Políticas de SLURM](slurm_policies.md).

`--frozen` evita que `uv` vuelva a resolver dependencias dentro del trabajo: usa exactamente las versiones de `uv.lock`.

Si usas la opción 1, activa el entorno como siempre dentro del script:

```bash
source ~/envs/miproy/bin/activate
python train.py
```

## Cuidar tu cuota

La caché de `uv` vive en tu home y cuenta para tu cuota de 50 GB. Revisa tu uso con `cluster-quota` (ver [Almacenamiento](../storage.md)) y libera espacio cuando lo necesites:

```bash
du -sh ~/.cache/uv   # cuánto ocupa tu caché
uv cache prune       # borra lo que ningún entorno usa (seguro, hazlo seguido)
uv cache clean       # vacía la caché completa (tus entornos se rearman con uv sync)
```

Para borrar un entorno que ya no usas, elimina su carpeta: `rm -rf ~/envs/miproy` o la carpeta `.venv` del proyecto.

## Errores comunes

- **`ModuleNotFoundError` en el trabajo**: ejecutaste `python` sin activar el entorno. Usa `uv run python ...` o activa el entorno en el script.
- **`Disk quota exceeded`**: ejecuta `uv cache prune`; si no basta, `uv cache clean` y borra entornos que ya no uses.
- **`Waiting to acquire lock`**: otro proceso tuyo está usando la caché (por ejemplo, otro trabajo instalando paquetes). Es normal: `uv` espera a que termine y continúa.
