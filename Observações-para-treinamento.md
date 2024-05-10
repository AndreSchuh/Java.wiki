# Exemplo de conflito com Github

![image](https://github.com/AndreSchuh/java-test/assets/29099986/1893d41e-d96a-437e-91cc-4ed2b58f99c9)


## Como resolver?

 - Quando ocorrer erro ao realizar o Pull Request para a branch, significa que na branch remota existem novos commits que não estão na sua branch local.
 - Para resolver é necessário atualizar as branchs locais com a versão remota.
   - Primeiro realizar o update do project, ou o git fetch.
   - Mergear a branch remota na branch local, resolvendo os conflitos, preferencialmente na interface da IDE (Intellij).
 - Depois dos conflitos resolvidos, realizar novo Push, enviando as alterações locais para o repo remoto.
 - Por último o Pull Request aberto deve ter sido resolvido.
   

# Gerar artefato Jar

- É comum em projetos de estudos existir várias classes Main. 
- Para gerar um artefato `jar` que possa ser enviado e executado em qualquer máquina, é necessário definir um `manifest`.
- Em projetos que utilizam o gestor de dependências `gradle`, deve ser incluído o manifest dentro do arquivo `build.gradle`, conforme abaixo:
```
jar {
    manifest {
        attributes(
            'Main-Class': 'br.andre.estudos.strings.StringsMain'
        )
    }
}
```