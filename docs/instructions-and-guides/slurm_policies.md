# Políticas de SLURM

Debido a la diversidad de cargas de trabajo existentes en el clúster, se ha definido una política de uso de recursos que establece las condiciones bajo las cuales los usuarios pueden ejecutar sus trabajos.

La política busca que los proyectos principales del clúster, **LatamGPT** (con mayor peso en Lascar) y **Traductor** (con mayor peso en Ranokau), puedan ejecutar sus trabajos de manera ordenada, a la vez que otros proyectos puedan correr código sin mayores inconvenientes. Para ello, también considera el uso histórico de cada usuario para evitar una utilización desproporcionada de los recursos disponibles.

A continuación, se describen las particiones, colas de trabajo (QoS) y mecanismos de priorización utilizados por Slurm.

## Particiones

Las particiones son la forma en que se agrupan los nodos del clúster de acuerdo con sus características y capacidades. Cada partición define un conjunto de nodos sobre los cuales pueden ejecutarse los trabajos asociados a ella.

En el clúster se han definido las siguientes particiones:

| **Partición** | **Nodos**        | **Accounts permitidos** | **QoS permitidos** |
| ------------- | ---------------- | ----------------------- | ------------------ |
| `cenia`       | lascar, ranokau  | `default-account`       | `debug`, `regular` |
| `lascar`      | lascar           | `latamgpt`              | `lascar-unlimit`   |
| `ranokau`     | ranokau          | `project-translator`    | `ranokau-unlimit`  |

La partición `cenia` está destinada a otros proyectos e investigadores, y puede ejecutar trabajos en ambos nodos. Las particiones `lascar` y `ranokau` están destinadas a los proyectos LatamGPT y Traductor, respectivamente, y no poseen los límites máximos de recursos por trabajo de la cola `regular`.

Los trabajos de los proyectos principales tienen prioridad sobre los de la partición `cenia`: si un trabajo de `latamgpt` o `project-translator` necesita recursos ocupados por un trabajo de `cenia`, Slurm podrá re-encolar este último (ver [Preemption de trabajos](#preemption-de-trabajos)).

En todas las particiones se reservan 16 CPU y 64 GB de memoria de cada nodo para el sistema.

### Relación entre GPUs, CPU y memoria

En cada partición, la cantidad de GPUs solicitadas por un trabajo determina también la cantidad de CPU y memoria que se le asigna por defecto, si no se declaran explícitamente en la definición del trabajo, y el máximo que puede solicitar.

| **Partición**       | **Memoria por GPU** (`DefMemPerGPU`) | **CPU por GPU** (`DefCPUPerGPU`) |
| ------------------- | ------------------------------------ | -------------------------------- |
| `cenia`             | 32 GB                                | 8                                |
| `lascar`, `ranokau` | 64 GB                                | 16                               |

Por ejemplo, en `cenia`, donde se establecen 8 CPU y 32 GB de memoria por GPU, un trabajo que solicite 2 GPUs dispondrá de 16 CPU y 64 GB de memoria, siempre respetando los límites máximos definidos para la cola de trabajo (QoS).

Por este motivo, la cantidad de GPUs solicitadas por un trabajo no debe considerarse únicamente como un límite de aceleradores, ya que también afecta la cantidad de CPU y memoria que puede utilizar.

## Colas de trabajo (QoS)

Las colas de trabajo son el mecanismo utilizado por Slurm para clasificar y gestionar los trabajos enviados al clúster de acuerdo con distintas políticas de ejecución. Estas se implementan mediante **Quality of Service (QoS)**, que permiten establecer diferentes condiciones y restricciones para los trabajos asociados a cada cola.

Cada QoS define parámetros como el tiempo máximo de ejecución, la cantidad de recursos que puede utilizar un trabajo, la cantidad de trabajos que un usuario puede ejecutar simultáneamente y la prioridad asociada a la cola.

En el clúster se han definido las siguientes colas de trabajo:

| **QoS**           | **Límite<br>de tiempo** | **Máx. recursos<br>por job**   | **Máx. jobs<br>simultáneos** | **Máx.<br>submits** | **Particiones** | **Prioridad** | **Preemptable por**                            |
| ----------------- | ----------------------- | ------------------------------ | ---------------------------- | ------------------- | --------------- | ------------- | ---------------------------------------------- |
| `debug`           | 1 hora                  | Sin límite                     | 1                            | 4                   | `cenia`         | Media         | `lascar-unlimit`, `ranokau-unlimit`            |
| `regular`         | 24 horas                | 4 GPU, 64 CPU y 256 GB de RAM  | 4                            | 32                  | `cenia`         | Baja          | `debug`, `lascar-unlimit`, `ranokau-unlimit`   |
| `lascar-unlimit`  | 2 semanas               | Sin límite                     | 8                            | 32                  | `lascar`        | Alta          | Ninguna                                        |
| `ranokau-unlimit` | 2 semanas               | Sin límite                     | 8                            | 32                  | `ranokau`       | Alta          | Ninguna                                        |
| `reserved`        | Según necesidad         | Sin límite                     | Sin límite                   | Sin límite          | Según necesidad | Según necesidad | Ninguna                                      |

**NOTA:** La cantidad máxima de GPUs por trabajo influye directamente en la cantidad máxima de CPU y memoria que se le puede asignar, de acuerdo con la tabla de [Relación entre GPUs, CPU y memoria](#relacion-entre-gpus-cpu-y-memoria).

**NOTA:** La cola de trabajo `reserved` no está asignada por defecto a ningún usuario ni account. Solo puede ser utilizada previa coordinación y autorización de la administración, en casos donde se requiera reservar uno o más nodos completos mediante las [Reservations](https://slurm.schedmd.com/reservations.html) de Slurm.

### Preemption de trabajos

Las colas de trabajo `debug` y `regular` son **preempteables**. Esto significa que los jobs de `debug` pueden ser puestos en pausa por jobs de `lascar-unlimit` o `ranokau-unlimit`, y los de `regular` por jobs de `debug`, `lascar-unlimit` o `ranokau-unlimit`.

La preemption se configura por QoS (`PreemptType=preempt/qos`) en modo `REQUEUE` (`PreemptMode=REQUEUE`): el trabajo pausado vuelve a la cola de espera y, cuando se reanuda, empieza de 0. Por ejemplo, un trabajo enviado por 24 horas que es pausado a la hora 1 de ejecución volverá a correr por 24 horas completas una vez reanudado. Por eso es importante que programen sus jobs para poder ser retomados y que guarden checkpoints para evitar perder progreso.

Los jobs tienen una ventana de protección de **1 hora** antes de poder ser elegibles de preemption, para asegurar que alcancen cierto progreso.

| **Tu proyecto**              | **Account**          | **Partición / QoS**                      | **¿Pueden desalojarte?** |
| ---------------------------- | -------------------- | ---------------------------------------- | ------------------------ |
| LatamGPT                     | `latamgpt`           | `lascar` / `lascar-unlimit`              | No                       |
| Traductor                    | `project-translator` | `ranokau` / `ranokau-unlimit`            | No                       |
| Otros proyectos e investigadores | `default-account` | `cenia` / `debug` o `regular`           | Sí (tras 1 h de protección) |

**Ejemplo:** perteneces a otro proyecto y envías un trabajo con `--partition=cenia --qos=regular`, que empieza a correr en `lascar`. Tres horas después, un miembro de LatamGPT envía un trabajo con `lascar-unlimit` que necesita esos recursos: Slurm re-encola el tuyo, que volverá a empezar desde 0 cuando haya espacio.

!!! tip "Usa checkpoints"
    Como un trabajo preempteable puede reiniciarse desde 0, guarda checkpoints periódicos para no perder progreso.

## Accounts

En Slurm, los accounts permiten asociar los trabajos a una cuenta determinada para efectos de administración, seguimiento y aplicación de políticas de uso de recursos.

En el clúster, cada usuario pertenece a un account según su proyecto, y este debe ser especificado al momento de enviar los trabajos:

| **Pertenencia**                      | **Account**          |
| ------------------------------------ | -------------------- |
| Miembros del proyecto LatamGPT       | `latamgpt`           |
| Miembros del proyecto Traductor      | `project-translator` |
| Otros proyectos e investigadores     | `default-account`    |

Para trabajos enviados mediante scripts, se debe indicar el account utilizando la directiva `#SBATCH`:

```bash
#SBATCH --account=default-account
```

En el caso de utilizar `srun` directamente, se debe especificar mediante el parámetro correspondiente:

```bash
srun --account=default-account ...
```

Reemplaza `default-account` por `latamgpt` o `project-translator` según corresponda. Se recomienda incorporar esta configuración en todos los trabajos para asegurar que Slurm pueda asociarlos correctamente al account correspondiente.

## Priorización de trabajos

La priorización de los trabajos se realiza mediante el **[Multifactor Priority Plugin](https://slurm.schedmd.com/priority_multifactor.html)** de Slurm. Este mecanismo calcula una prioridad para cada trabajo utilizando distintos factores, los cuales determinan qué trabajos tienen mayor probabilidad de ser seleccionados para su ejecución cuando los recursos se encuentran disponibles.

La prioridad no depende de un único criterio. Slurm combina diferentes factores para determinar la prioridad final de cada trabajo.

Los factores considerados dentro de la política definida para el clúster son:

* **Age Factor**: considera el tiempo que el trabajo lleva esperando en la cola. Mientras más tiempo permanece en estado `PENDING`, mayor es su aporte a la prioridad.
* **Job Size Factor**: considera la cantidad de recursos solicitados por el trabajo. En esta política se favorece a los trabajos que solicitan más recursos.
* **Fair-Share Factor**: considera el uso histórico de recursos del usuario. Mientras más recursos ha consumido respecto de los demás usuarios, menor es este factor.
* **QoS Factor**: corresponde a la prioridad asociada a la cola de trabajo (QoS) seleccionada para ejecutar el trabajo.
* **Association Factor**: corresponde a la prioridad asociada al account del usuario.

Los pesos definidos para estos factores son:

| **Factor**  | **Peso**   | **Peso relativo aproximado** |
| ----------- | ---------- | ---------------------------- |
| Age         | 10.000     | 0,09 %                       |
| Job Size    | 100.000    | 0,89 %                       |
| Fair-Share  | 100.000    | 0,89 %                       |
| QoS         | 1.000.000  | 8,92 %                       |
| Association | 10.000.000 | 89,21 %                      |

La prioridad final se obtiene conceptualmente mediante la combinación de estos factores:

```text
Job_Priority =
    (10000 * Age_Factor)
  + (100000 * Job_Size_Factor)
  + (100000 * FairShare_Factor)
  + (1000000 * QOS_Factor)
  + (10000000 * Association_Factor)
```

Los valores utilizados por cada factor son calculados internamente por Slurm y pueden variar según las características y el historial de utilización de cada trabajo y usuario.

### Factor de edad (Age Factor)

El factor de edad considera el tiempo que un trabajo permanece en estado `PENDING` desde el momento en que fue enviado. A medida que aumenta el tiempo de espera, también aumenta su contribución al cálculo de prioridad.

En esta política, el factor de edad posee una influencia relativamente baja frente a los demás factores. Su objetivo es evitar que un trabajo permanezca indefinidamente en espera, pero sin desplazar de forma significativa a trabajos con una prioridad superior.

Se establece un peso de:

```text
PriorityWeightAge = 10000
```

El factor alcanza su valor máximo cuando el trabajo lleva 1 día en estado `PENDING`.

### Factor de tamaño del job (Job Size Factor)

El factor de tamaño considera la cantidad de recursos solicitados por un trabajo.

En la política definida para el clúster, se busca otorgar una mayor prioridad relativa a los trabajos que requieren una mayor cantidad de recursos.

Esto evita que los trabajos grandes, como los entrenamientos que ocupan muchas GPUs, queden esperando indefinidamente mientras trabajos pequeños ocupan los recursos que se van liberando.

Este factor posee un peso de:

```text
PriorityWeightJobSize = 100000
```

Por lo tanto, entre trabajos con características similares, aquellos que requieran una mayor cantidad de recursos podrán obtener una prioridad relativa superior.

### Factor de Fair-Share

El factor de Fair-Share permite considerar el uso histórico de recursos realizado por los usuarios al determinar la prioridad de sus trabajos. Su valor se calcula automáticamente a medida que los usuarios ejecutan cómputo.

A medida que un usuario utiliza una mayor cantidad de recursos respecto de los demás usuarios, su factor de Fair-Share disminuye y, por lo tanto, sus nuevos trabajos pueden recibir una menor prioridad.

El objetivo de este mecanismo es distribuir de manera más equitativa los recursos del clúster, evitando que un usuario que haya utilizado una cantidad considerable de recursos tenga una ventaja permanente sobre aquellos que han tenido un menor nivel de utilización.

Este factor posee un peso de:

```text
PriorityWeightFairshare = 100000
```

Un usuario que utilice recursos de manera intensiva durante un período determinado verá reducida progresivamente la prioridad asociada al Fair-Share de sus trabajos posteriores.

### Recuperación de prioridad mediante Half-Life Decay

Para evitar que el historial de utilización afecte permanentemente la prioridad de un usuario, Slurm utiliza el mecanismo **Half-Life Decay**.

Este mecanismo permite que el sistema "olvide" progresivamente parte de los recursos utilizados, de modo que el usuario vaya recuperando su prioridad en el factor de Fair-Share.

La configuración considerada para esta política establece un período de recuperación de 7 días.

Por ejemplo, si un usuario utilizó 1.000 horas de GPU durante la semana 1 y en las semanas siguientes no utilizó recursos, su influencia histórica se reducirá progresivamente:

```text
Semana 1: 1000 horas
Semana 2:  500 horas
Semana 3:  250 horas
Semana 4:  125 horas
...
```

Esto no significa que se elimine completamente el historial cada siete días. En cambio, la influencia del uso acumulado se reduce a la mitad durante cada período de Half-Life.

De esta manera, un usuario que haya utilizado muchos recursos podrá recuperar progresivamente su prioridad si posteriormente reduce su consumo.

### Actualización del cálculo de prioridad

El período de Half-Life y la frecuencia con la que Slurm recalcula la prioridad son mecanismos diferentes.

El **Half-Life Decay** determina cuánto tarda en reducirse la influencia del uso histórico, mientras que `PriorityCalcPeriod` determina cada cuánto tiempo se realizan los cálculos relacionados con la prioridad.

Para esta política se considera:

```text
PriorityCalcPeriod = 5 minutos
```

Por lo tanto, los factores que determinan la prioridad pueden ser recalculados periódicamente. Como consecuencia, la prioridad de un trabajo que se encuentra actualmente en estado `PENDING` puede cambiar mientras permanece en la cola.

### Factor de cola de trabajo (QoS Factor)

El factor de QoS corresponde al valor de prioridad asociado a la cola de trabajo seleccionada para ejecutar un trabajo.

Cada QoS posee una prioridad determinada de acuerdo con las necesidades que busca cubrir dentro de la política del clúster.

En esta política:

* `lascar-unlimit` y `ranokau-unlimit` poseen una prioridad alta.
* `debug` posee una prioridad media.
* `regular` posee una prioridad baja.
* `reserved` posee una prioridad que se establece según necesidad.

Por este motivo, los usuarios deben seleccionar la cola que mejor se adapte a las características de su trabajo.

La elección de una QoS determina tanto las restricciones de ejecución del trabajo como su prioridad relativa frente a otros trabajos que se encuentren esperando recursos.

El peso definido para este factor es:

```text
PriorityWeightQOS = 1000000
```

### Factor de asociación (Association Factor)

El factor de asociación corresponde a la prioridad que tiene la asociación entre un usuario y su account. Cada account posee la siguiente prioridad:

| **Account**          | **Prioridad** | **Pertenencia**                    |
| -------------------- | ------------- | ---------------------------------- |
| `default-account`    | 10            | Otros proyectos e investigadores   |
| `latamgpt`           | 100           | Miembros del proyecto LatamGPT     |
| `project-translator` | 100           | Miembros del proyecto Traductor    |

El peso definido para este factor es:

```text
PriorityWeightAssoc = 10000000
```

Debido a su elevado peso, el account del usuario constituye el factor con mayor influencia sobre la prioridad final de un trabajo. De esta forma, los proyectos principales mantienen su prioridad, mientras que los demás factores permiten balancear las cargas de trabajo entre usuarios de un mismo account.

## Ejecución de código por fuera de Slurm

Dado que Slurm ordena las cargas de trabajo de todos los usuarios, no está permitido ejecutar código sin que pase primero por Slurm. Todo trabajo debe enviarse mediante `sbatch` o `srun`.

## Solicitud de recursos computacionales adicionales

En caso de requerir una cantidad de recursos superior a los límites establecidos para las colas o particiones disponibles, se deberá consultar el procedimiento correspondiente para la [Solicitud de Recursos Adicionales](../additional_resources.md).

La administración del clúster revisará la solicitud de acuerdo con las necesidades del trabajo y la disponibilidad de recursos, de ser aceptada, la reserva se asignará mediante las [Reservations](https://slurm.schedmd.com/reservations.html) de Slurm y se enviarán los pasos para ocupar la reserva de recursos. Puedes consultar las reservas vigentes y durante cuánto tiempo estarán reservados los nodos con `scontrol show reservation`.
