# Caso: sistema de empleados

Una empresa tiene diferentes tipos de empleados:
- Empleado administrativo
- Empleado de ventas
- Empleado de soporte

Todos los empleados tienen:
- Código
- Nombre
- Sueldo

Además, cada tipo de empleado tiene características específicas.

```plantuml
@startuml

class Employee {
    - id: String
    - name: String
    - salary: double

    + showInformation(): void
    + calculateSalary(): double
}

class AdministrativeEmployee {
    - bonus: double
}

class SalesEmployee {
    - commission: double
}

class SupportEmployee {
    - overtimeHours: int
}

Employee <|-- AdministrativeEmployee
Employee <|-- SalesEmployee
Employee <|-- SupportEmployee

```