codigo = input("Ingrese un código o con el formato AÑO-CATEGORÍA-PAÍS: ")

1-def validar(codigo):
    if codigo is None or codigo == "":
        print("Error: El código no puede estar vacío o ser None.")
        return False
 ## esto se usa en caso de que no se ingrese nada o sea None haci se valúa y se manda error se finaliza el codigo ## 
      
2-categoria= codigo[4:-2]  
print(categoria)
## descarta las primeras 4 dígitos y los últimos dos dejando la categoría del centro ##

3-if codigo.endswith("SV"):   
print("Ruta Local")
else:
    print("Ruta Internacional")
## hace la comprobación del final de código al ser SV pone un mensaje ruta local si no es eso determina que es internacional en cualquier otro caso ## 
