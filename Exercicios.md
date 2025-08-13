**Exercicios**

1) Após importar o módulo math calcule:

```python
from math import *

x = cos(pi/2) + sin(pi/2)

print(x)
```

```python
from math import *

x = 9 ** 0.5

print(x)
```
```python
import calendar

# 1) Verificar se 2018 é bissexto
print(calendar.isleap(2018))  # False

# 2) Dia da semana de 22/05/1992
# weekday() retorna: 0 = segunda, ..., 6 = domingo
dia_semana = calendar.weekday(1992, 5, 22)
dias = ["Segunda", "Terça", "Quarta", "Quinta", "Sexta", "Sábado", "Domingo"]
print(dias[dia_semana])  # Sexta

# 3) Dia da semana em que julho de 2000 começou
primeiro_dia = calendar.weekday(2000, 7, 1)
print(dias[primeiro_dia])  # Sábado
```
---
**Variaveis e Tipos**

```python
# 1) Tipos das variáveis
x = 1
y = 2.3
z = x + y
print("1) Tipo de x:", type(x))  # int
print("   Tipo de y:", type(y))  # float
print("   Tipo de z:", type(z))  # float

# 2) Divisão de inteiros
x = 1
y = 4
z = x / y
print("\n2) Valor de z:", z)  # 0.25

# 3) Divisão com float
x = 1.0
y = 4
z = x / y
print("\n3) Valor de z:", z)  # 0.25

# 4) Cálculo do IMC
peso = 90   # exemplo
altura = 1.88  # exemplo
imc = peso / (altura ** 2)
print("\n4) Meu IMC é:", imc)
```

**Operadores**
```python
# 1) Operadores e comparações com x
x = 7

print("1) x * 2 é maior que 10? ->", x * 2 > 10)      # True
print("   x / 3 é menor que 5? ->", x / 3 < 5)        # True
print("   x ao quadrado é igual a 49? ->", x ** 2 == 49)  # True

# 2) Operadores e comparações com y
y = 3

print("\n2) y é menor que 10 e x é maior que 10? ->", y < 10 and x > 10)  # False
print("   y é maior ou igual a 3 ou x é igual a 8? ->", y >= 3 or x == 8) # True
print("   y não é igual a 4? ->", y != 4) 
```
---
**Strings**
```python
# 1) Extraindo substrings
s = "Curso de graduação Universidade Univille Campus - Joinville!"

univille = s[34:42]   # "Univille"
joinville = s[52:61]  # "Joinville"

print("1) Univille:", univille)
print("   Joinville:", joinville)

# 2) Slicing [::-1] -> inverte a string
invertida = s[::-1]
print("\n2) String invertida:", invertida)
```
---
**Listas**
```python
pib = [
    ["china", 23120],
    ["usa", 19360],
    ["india", 9447],
    ["japan", 5405],
    ["germany", 4150],
    ["russia", 4000],
    ["indonesia", 3243],
    ["brazil", 3219]
]

# Valor do PIB da Turquia (em bilhões de dólares, exemplo)
pib_turquia = 3065  

# Adicionando à lista
pib.append(["turkey", pib_turquia])

print(pib)
```
