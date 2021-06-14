# Importante!
- Toda vez que queremos informações de um arquivo ele é aberto e permanece assim até que seja fechado.
- É necessário fechar o arquivo depois das operações utilizadas por você.
- Podemos armazenar o conteúdo numa variável, pra facilitar a manipulação, e logo em seguida fechar o arquivo.

---

## Imagine que temos um arquivo chamado arquivo.txt na pasta onde estamos trabalhando:
> primeira linha
>
> segunda linha
> 
> mais linhas

### Para abrir um arquivo o mais recomendável é usar um administrador de contexto(context manager):
- Desse jeito o arquivo é aberto e depois de usado é fechado automaticamente(permanece aberto só até o fim da indentação).
#### Arquivo txt de exemplo:

```
with open('arquivo.txt') as arquivo:
    arq = arquivo.readlines()
print(arq)
```

> ['primeira linha\n', 'segunda linha\n', 'mais linhas\n']
- *Caso você esteja se perguntando o que é o **\n**. Ele é um caractere pra indicar que depois dele deve se seguir uma nova linha. O caractere **\t**, por exemplo, significa que depois dele vai um tab(usualmente 4 espaços).*
- Com o método `readlines()` você recebe cada linha como o item de uma lista.
- Caso você queira o texto inteiro numa string, só usar o comando `read()`. O resultado seria:
> 'primeira linha\nsegunda linha\nmais linhas\n'
- Você ainda pode pegar uma linha de cada vez com o comando `readline()`, mas lembre-se que você precisa fazer isso dentro do `with`.

### Para escrever em um arquivo você precisa abrir o arquivo(ele pode ser inexistente antes de você escrever algo nele) e colocar em modo escrita(*w* de write). 
- Esse modo é definido no segundo parâmetro do administrador de contexto.
- Use o comando `write()` pra escrever no arquivo.
- Se você utilizar apenas *w* e quiser escrever mais coisas depois nesse arquivo ele vai ser sobrescrito. Ou seja, vai apagar o que tinha antes.
- Caso você queira simplesmente **adicionar** coisas ao arquivo criado, você precisa usar no segundo parâmetro o *a*(append).
#### Ex:

```
with open('arquivo.txt', 'w') as arquivo:
    arquivo.write('primeira linha teste')
```

- Quando você for abrir o arquivo.txt ele deverá aparecer:
> primeira linha teste

- Se você repetir o processo de forma igual e colocar outra frase, você deverá ver só a última frase que escreveu. Por ex:
> segunda linha

- Pra adicionar um texto é só usar:

```
with open('arquivo.txt', 'a'):
    arquivo.write('terceira linha')
```

- Então você deverá ver:
> segunda linhaterceira linha

- Aqui aparece a importância da quebra de linha(***\n***).
- Você pode utilizar o método `writelines()` pra automaticamente começar a escrever na linha seguinte. Ex:

```
with open('arquivo.txt', 'a'):
    arquivo.writelines('quarta linha\n')
    arquivo.write('última linha')
```

- Então você deverá ver:
> segunda linhaterceira linha
>
> quarta linha
>
> última linha

---

## Arquivos json
- Necessitam uma biblioteca pra isso. `import json`.
- A vantagem é que recebemos um dicionário diretamente, facilitando a manipulação dos dados.

```
import json
with open('arquivo.json') as arquivo:
    arq = json.load(arquivo)
print(arq)
print(type(arq))
```

> {'nome1': 'Pedro', 'nome2': 'Maria', 'nome3': 'João', 'nome4': 'Marcela'}
>
> dict

- Arquivos json aceitam listas de dicionários, então a profundidade do arquivo e sua complexidade podem aumentar.
- Estejam sempre atentos se vocês estão numa parte de lista `[]` ou de dicionário `{}`. Isso vai evitar que vocês caiam em erros ou consigam solucionar alguns caso sejam desse tipo.

