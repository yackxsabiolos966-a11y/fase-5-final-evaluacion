# Funcion para calcular las horas y clasificar la jornada
def calcular_jornada(matriz):

    for recurso in matriz:
        nombre = recurso[0]

        # Sumar las horas de lunes a viernes
        total = sum(recurso[1:6])

        # Clasificar la jornada laboral
        if total > 40:
            clasificacion = "Sobretiempo"
        else:
            clasificacion = "Horario estandar"

        # Mostrar resultados
        print("Recurso:", nombre)
        print("Total de horas:", total)
        print("Clasificacion:", clasificacion)
        print("--------------------------")


# Crear matriz con 4 recursos
matriz = [
    ["Carlos", 8, 8, 8, 8, 10],
    ["Maria", 8, 8, 8, 8, 8],
    ["Pedro", 7, 8, 8, 8, 7],
    ["Laura", 9, 9, 9, 8, 9]
]

# Llamar a la funcion
calcular_jornada(matriz)
