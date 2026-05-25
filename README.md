[calculadora.py](https://github.com/user-attachments/files/28234784/calculadora.py)
numero1 = float(input('Digite o primeiro número: '))
numero2 = float(input('Digite o segundo número: '))

print('Escolha a operação:')
print('1 - soma')
print('2 - subtração')
print('3 - multiplicação')
print('4 - divisão')

operacao = input('Digite o número da operação desejada: ')

if operacao == '1':
    resultado = numero1 + numero2
    print(f'Resultado da soma: {resultado}')

elif operacao == '2':
    resultado = numero1 - numero2
    print(f'Resultado da subtração: {resultado}')

elif operacao == '3':
    resultado = numero1 * numero2
    print(f'Resultado da multiplicação: {resultado}')

elif operacao == '4':
    if numero2 != 0:
        resultado = numero1 / numero2
        print(f'Resultado da divisão: {resultado}')
    else:
        print('Erro: divisão por zero!')

else:
    print('Operação inválida!')
