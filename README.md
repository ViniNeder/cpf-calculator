cpf = input("Digite seu CPF, sem pontos: ")
soma_cpf = 0
peso1 = 10

#VERIFICAÇÃO DO CPF
while True:
  if len(cpf) != 11:
    print("O CPF precisa ter 11 dígitos.")
    cpf = input("Digite novamente: ")
    continue
  else:
    break

#PRIMEIRO DÍGITO
for digito in cpf[:9]:
    soma_cpf += int(digito) * peso1
    peso1 -= 1  # Diminui o peso (10, 9, 8... até 2)

primeirodigito = (soma_cpf*10)%11
  
#SEGUNDODIGITO
soma_cpf2 = 0
peso2 = 11
cpf_calculo = cpf[:9] + str(primeirodigito)

for digito in cpf_calculo:
  soma_cpf2 += int(digito) * peso2
  peso2 -= 1

segundodigito = (soma_cpf2*10)%11

#SAIDAS
if primeirodigito > 9:
  primeirodigito = 0
  print(f"Seu primeiro dígito é: {primeirodigito}")
else:
  print(f'Seu primeiro digito é: {primeirodigito}')

if segundodigito > 9:
  segundodigito = 0
  print(f"Seu segundo dígito é: {segundodigito}")
else:
  print(f'Seu segundo digito é: {segundodigito}')
