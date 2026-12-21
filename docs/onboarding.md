# Primeros Pasos / Registro

## Solicitar acceso al clúster CENIA

Para obtener acceso al clúster CENIA debes completar el siguiente formulario de registro:

[Formulario de Registro](https://forms.gle/4EBHgjneacJcb52aA){ .md-button }

Una vez procesada tu solicitud, recibirás tu usuario para acceder al cluster.

## Primera conexión al clúster

El nodo de entrada del clúster es **Ahsoka**. Para conectarte, abre una terminal y ejecuta:

```bash
ssh ahsoka
```

Reemplaza `<usuario>` con el nombre de usuario que recibiste.

### ¿Ya tienes acceso?

Para configurar alias de conexión u otras opciones avanzadas, consulta la guía completa en [Uso de SSH](instructions-and-guides/ssh.md).

### ¿Cómo envío mis trabajos?

Este clúster funciona utilizando SLURM como sistema de cola de tareas, para ver más detalles de como correr tus trabajos, puedes ir la guía completa en [Uso de SLURM](instructions-and-guides/slurm.md).