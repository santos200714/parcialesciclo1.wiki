nombrecompleto = input("Ingrese su nombre completo: ")

cambios = nombrecompleto.split()
## vuelve el nombre en una lista  segun los espasios entre si
invertir = cambios[::-1]
## invierte el nombre complto ponindo los apellidos primero
for palabra in invertir:
    palabrafinal = "" 
    
    
    for letra in palabra:
        palabrafinal += letra + "."
    ## suma el punto entre cada letra
    
    palabrafinal = palabrafinal[:-1]
    print(palabrafinal)
## imprime la palabra final ya con los cambios