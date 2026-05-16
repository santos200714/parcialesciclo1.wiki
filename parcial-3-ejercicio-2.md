from decimal import Decimal, InvalidOperation

total = Decimal("0.0")
## fija al iniciar decimal en 0.0## 

while True:
    try:
        entrada = input("Ingrese el precio (cero para terminar): ")
        if entrada == "0":
            break
## solicita precios al ingresar 0 finalisa el codigo## 

        precio = Decimal(entrada)
        total += precio
## esto va sumando cada precio que es ingresado## 

    except InvalidOperation:
        print("Error: Por favor, ingrese un número válido.")
## esto tira error al ingresar letras## 

print(f"El total es :$ {total:.2f}")
## muestra el total final de todos los montos ingresados## 