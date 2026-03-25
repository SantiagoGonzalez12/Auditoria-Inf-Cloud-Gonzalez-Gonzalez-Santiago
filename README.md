# Reto de Refactorización. TechNova Cloud v2.0

## a. ¿Cuántas líneas de código habéis ahorrado al usar grupos?

Con los grupos hemos ahorrado aproximadamente de 15 a 20 líneas de código por cada vez que necesitemos crear un centro de datos. Al crear grupos con los atributos (id, rack, estado) y los componentes del hardware (CPU, RAM, GPU y discos), se reduce mucho la complejidad y se mejora la adición de nuevos centros de datos.

## b. ¿Qué error os da VS Code si intentáis poner dos servidores con el mismo ID?

Como hemos aplicado la restricción unique al final del esquema (<xs:unique name="UnicoID">), VS Code nos dará un error como este:

*cvc-identity-constraint.4.1: Duplicate unique value [srv-web-01] found for identity constraint "UnicoID" of element "catalogo_cloud".*
