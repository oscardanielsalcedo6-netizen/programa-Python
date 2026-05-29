[Evalucion final POA 2.py](https://github.com/user-attachments/files/28375463/Evalucion.final.POA.2.py)
# programa-Python# Nombre del estudiante: Oscar Daniel Salcedo Quesada
# Grupo: 213022_612
# Programa: Fundamentos de programacion (213022A_2201)
# Código Fuente: autoría propia

#____________

# ==================================
# PROBLEMA 5 – HORAS SEMANALES
# ==================================

# Función para calcular horas y clasificar jornada
def calcular_horas(horas):

    total = sum(horas)

    if total > 40:
        estado = "Sobretiempo"
    else:
        estado = "Horario Estándar"

    return total, estado


# MATRIZ
# [Nombre, Lunes, Martes, Miercoles, Jueves, Viernes]

recursos = [

["Juan",8,8,9,8,9],
["Maria",7,8,8,8,8],
["Carlos",10,9,9,8,9],
["Ana",8,8,8,8,8]

]

print("\nREPORTE DE HORAS SEMANALES\n")


for recurso in recursos:

    nombre = recurso[0]

    horas = recurso[1:]

    total, estado = calcular_horas(horas)

    print("Nombre:", nombre)
    print("Total horas:", total)
    print("Clasificación:", estado)

    print("----------------------")
