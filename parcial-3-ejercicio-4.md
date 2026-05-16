def registro():
    resultados = [] 
## guarda cada numero que ya pasa por el bucle no es multiplo de 3 ni es el numero 42
    for numero in range(1, 51):
        if numero == 42:
            break
        elif numero % 3 == 0:
            continue  
        else:
            print(f"procesando registro ID: {numero}")
            resultados.append(numero)  
  ## va imprimiendo uno por uno los que cumple lo debido
    return resultados

print(registro())
## imprime todo el rgistro de numeros