# calculadora.py

numero1 = float(input("Digite o Primeiro número: "))

numero2 = float(input("Digite o Segundo número: "))

 

print("Escolha a operação: ")

print("1 - soma")

print("2 - subtração")

print("3 - Multiplicação")

print("4 - Divisão")

 

operacao = input("Digite o número da operação desejada: ")

 

if operacao == "1":

    resultado = numero1 + numero2

    print(f"Resultado da soma: {resultado}")

elif operacao == "2":

    resultado = numero1 - numero2

    print(f"Resultado da subtração: {resultado}")

elif operacao == "3":

    resultado = numero1 * numero2

    print(f"Resultado da multiplição: {resultado}")

elif operacao == "4":

    resultado = numero1 / numero2

    print(f"Resultado da divisão: {resultado}")