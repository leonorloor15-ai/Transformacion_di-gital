# Transformacion_di-gital
La transformación digital es fundamental para la ciencia de datos porque convierte procesos y registros tradicionales en información digital ordenada, generando así la materia primera necesaria para analizar patrones, automatizar tareas y tomar mejores decisiones basadas en evidencia real en lugar de suposiciones
## Ejemplo de codigo
´´´´Python
def calcular_promedio(numeros):
    #Calcula y devuelve el promedio de una lista de números.
    if not numeros:
        raise ValueError("La lista no puede estar vacía para calcular el promedio.")

    return sum(numeros) / len(numeros)

#usp/o
valores = [7.75, 8, 10, 9.8, 6]
promedio = calcular_promedio(valores)
print(f"Promedio: {promedio}")
