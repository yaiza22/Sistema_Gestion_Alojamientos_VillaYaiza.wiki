### Contexto del proyecto

El **sistema de gestión de alojamientos** se desarrolla con la finalidad de **satisfacer las exigencias operativas de Alojamientos Villa Yaiza**. Nuestro stakeholder principal es Ana Lucía Dueñez Vanegas, quien es la administradora o gestora principal de la empresa y quién validará y aceptará los avances del producto. Alojamientos Villa Yaiza es un negocio familiar que consiste en el alquiler de diversas propiedades con fines turísticos, la localidad principal en la que se centrará el sistema de gestión es la finca "Villa Yaiza", la cual se utiliza para eventos, vacaciones y fiestas. 


Actualmente, la administración se realiza de forma completamente manual y desorganizada, las reservas se registran por WhatsApp o en una agenda y no hay una forma centralizada de ver todas las reservas, no es posible generar reportes de ingresos financieros por falta de organización e históricos de datos, los contratos de alquiler se elaboran manualmente con plantillas básicas lo que genera demoras, y no existe control escrito del inventario de los bienes inmuebles o se lleva de un modo informal.


Se desarrollará un sistema de gestión web interno (no público para clientes) que estará publicado en internet pero que también funcionará offline por los problemas de señal identificados en la locación de la finca. Este sistema organizará las operaciones administrativas el negocio de manera centralizada y segura, con los siguientes módulos principales:

* Gestión de reservas (check-in, check-out, calendario digital, registro de fechas, propiedades, clientes y cálculo automático de precios según reglas definidas)
* Generación automática de contratos digitales en PDF a partir de los datos de la reserva
* Registro y control básico de ingresos/pagos y operación de las propiedades con reportes simples (gráficas y reportes PDF)
* Gestión de inventario de la finca y aptos. (CRUD de ítems con posibilidad de marcar daños y costos asociados, checklist dinámico y checklist en PDF).
* El sistema incluirá autenticación para que solo los administradores del negocio puedan acceder y mantener todo actualizado desde cualquier dispositivo.
* El sistema será una PWA para evitar problemas de funcionamiento por dificultades de señal