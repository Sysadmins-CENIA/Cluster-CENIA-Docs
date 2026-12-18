# Hardware del Clúster

## Arquitectura

El clúster está compuesto por dos tipos de nodos:

- **Nodo de entrada (Ahsoka):** punto de acceso al clúster, preparación y envío de tareas. **No ejecuta cargas intensivas.**
- **Nodos de cómputo (Lascar y Ranokau):** ejecutan los trabajos y contienen CPU, RAM y GPU compartidos entre usuarios (ver [Políticas de SLURM](instructions-and-guides/slurm_policies.md)).

![Diagrama de la arquitectura del cluster](img/cluster-architecture.svg)

## Nodos de cómputo disponibles

| Nodo | CPU | GPU |
|------|-----|-----|
| Lascar | 2× AMD EPYC 7763 | 8× NVIDIA A100 |
| Ranokau | 2× AMD EPYC 7763 | 8× NVIDIA A100 |
