#### O comando que mostra alguma informação na tela é o print()

`print('Eu vou aparecer na tela.')`
>Eu vou aparecer na tela.

---

#### Se você quer printar uma variável diretamente e está usando python 3.6 ou mais novo, use f-strings

```
nome = Python
print(f'A variável nome é: {nome}')
```

>A variável nome é: Python

---

#### O input sempre retorna um tipo string. Se você quiser outro tipo de variável, é preciso fazer a conversão.

```
num = input('Digite um número: ')
print(f'O tipo da variável num é: {type(num)}')
print(f'Convertendo para inteiro...')
num = int(num)
print(f'Agora o tipo da variável num é: {type(num)}')
```

>Digite um número: 5
>
>O tipo da variável num é: str
>
>Convertendo para inteiro...
>
>Agora o tipo da variável num é: int

---

#### Comparações:
1. `x == y` **x igual a y**
2. `x != y` **x diferente de y**
3. `x > y` **x maior que y**
4. `x >= y` **x maior ou igual a y**
5. `x < y` **x menor que y**
6. `x <= y` **x menor ou igual a y**

##### Tipos não matemáticos:

7. `x in y` **x em y**

*Confere se a variável x existe em y. Usado com listas, tuplas, dicionários...*

Ex:

```
num = 25
lista = [1, 5, 25, 50]
print(num in lista)
```

>True