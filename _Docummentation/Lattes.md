# Atualização de currículos Lattes

## Visão geral

A página de uma pessoa, em `/person/{id}`, oferece o botão **Atualizar informações acadêmicas**. Ele envia uma requisição `POST` para:

```text
/person/{id}/atualizar
```

Exemplo da página documentada:

```text
https://cip.brapci.inf.br/cyracris/index.php/person/3
```

Nesta URL, o botão chama:

```text
POST /person/3/atualizar
```

A rota está protegida por CSRF e é implementada por `Docent::atualizar()`:

- [app/Config/Routes.php](../app/Config/Routes.php)
- [app/Controllers/Docent.php](../app/Controllers/Docent.php)
- [app/Views/docent/show.php](../app/Views/docent/show.php)

## Configuração

A atualização depende das seguintes variáveis de ambiente:

| Variável | Uso |
|---|---|
| `lattes.collectionEnabled` | Habilita ou desabilita o botão e o processamento da atualização |
| `lattes.apiToken` | Token usado no serviço BRAPCI de consulta ao Lattes |
| `lattes.verifySsl` | Habilita ou desabilita a validação TLS da requisição |
| `lattes.caBundle` | Caminho do arquivo CA usado quando a validação TLS está habilitada |

O botão é desabilitado na interface quando `lattes.collectionEnabled` está falso. Se a requisição chegar mesmo desabilitada, o servidor também verifica essa configuração e interrompe o processo.

Não registre o valor do token de `lattes.apiToken` nesta documentação ou em outros arquivos versionados.

## Pré-condições

Antes de consultar o currículo, `Docent::atualizar()` exige:

1. Coleta Lattes habilitada.
2. Cadastro da pessoa existente.
3. `lattes_id` preenchido com exatamente 16 dígitos numéricos.

Se o registro tiver o campo `use` apontando para outro indivíduo, a atualização usa o cadastro principal:

- `use = 0`: o próprio cadastro é o pesquisador principal.
- `use != 0`: o indivíduo indicado por `use` recebe os dados importados.

O cadastro acessado pela URL é preservado como destino do redirecionamento.

## Origem do arquivo XML

O sistema procura primeiro o arquivo em `_repository/`:

```text
_repository/{lattes_id}.zip
```

Também aceita temporariamente:

```text
_repository/{lattes_id}
```

O arquivo local é reutilizado enquanto tiver até 30 dias, contados pela data de modificação do arquivo. Se não existir, se a data de modificação não puder ser lida ou se o arquivo tiver mais de 30 dias, chama o serviço BRAPCI:

```text
https://brapci.inf.br/ws/api/
```

Parâmetros da consulta:

```text
verb=lattes
q={lattes_id}
token={lattes.apiToken}
```

O sistema exige resposta HTTP 200 e usa um arquivo temporário em `WRITEPATH` enquanto valida o conteúdo. O ZIP só é copiado para `_repository/{lattes_id}.zip` depois de passar pela validação.

Consequência prática: atualizações feitas dentro de 30 dias podem reutilizar o ZIP armazenado localmente. Depois desse prazo, uma nova solicitação é feita à API e o arquivo local é substituído após a validação do novo ZIP.

## Validação do ZIP e do XML

O método privado `lerXmlDoZip()` realiza os seguintes controles:

1. Abre o arquivo com `ZipArchive`.
2. Procura primeiro o arquivo `{lattes_id}.xml`.
3. Se não encontrar pelo nome, utiliza o primeiro `.xml` do ZIP.
4. Descompacta e analisa o XML com `SimpleXMLElement`.
5. Confere o atributo `NUMERO-IDENTIFICADOR` do XML.
6. Exige que `NUMERO-IDENTIFICADOR` seja igual ao ID Lattes solicitado.

Se a validação falhar, a atualização é interrompida e o usuário recebe uma mensagem de erro junto com o redirecionamento para a página da pessoa.

Após a validação, o XML é salvo em:

```text
_repository/lattes/{lattes_id}.xml
```

Esse arquivo é exibido na aba **Lattes XML** da página da pessoa.

## Dados pessoais extraídos

O método `extrairDados()` lê o nó `DADOS-GERAIS` do currículo e obtém:

- Nome completo;
- ORCID;
- Endereço eletrônico, convertido em e-mail;
- Nome e dados da instituição profissional;
- Data e hora de atualização registradas no XML;

O campo `lattes_updated_at` recebe data e hora no formato:

```text
Y-m-d H:i:s
```

### Regras de atualização do nome

O nome extraído do Lattes é gravado somente quando o cadastro atual possui o nome provisório:

```text
# Docente Lattes
```

Se a pessoa já tiver um nome informado pelo usuário ou pelo sistema, o nome do XML não substitui esse valor.

ORCID e e-mail só são aplicados quando possuem formato válido. Dados vazios não são usados para sobrescrever os campos existentes.

## Atualização dentro de uma transação

Os dados acadêmicos são atualizados em uma transação do banco:

1. Remove registros acadêmicos antigos relacionados aos indivíduos envolvidos;
2. Atualiza o cadastro principal;
3. Atualiza ou cria a instituição profissional;
4. Atualiza orientações;
5. Importa produções;
6. Importa projetos;
7. Confirma a transação.

Se a transação falhar, os dados não são aplicados.

## Limpeza dos dados acadêmicos

Antes da nova importação, `limparDadosAcademicos()` remove:

- Orientações em que o indivíduo seja orientador;
- Orientações em que o indivíduo seja estudante;
- Produções cujo `pesquisador_id` corresponda ao indivíduo;
- Projetos cujo `pesquisador_id` corresponda ao indivíduo.

Tabelas usadas:

```text
orientacoes
producoes
projetos
```

Essa limpeza garante que os dados reaproveitados correspondam ao conteúdo mais recente do currículo. Instituições, estudantes e fontes ainda podem ser reaproveitados ou criados durante a importação.

## Instituição profissional

`atualizarInstituicao()`:

1. Procura uma instituição pelo nome informado no XML.
2. Atualiza o registro existente ou cria uma nova instituição.
3. Grava o ID da instituição em `individuo.instituicao`.
4. Cria o vínculo em `individuo_instituicao`, quando ele ainda não existe.

O vínculo novo usa:

```text
tipo_vinculo = VINCULADO
principal = 1
```

## Orientações

`atualizarOrientacoes()` percorre os nós:

- `//ORIENTACOES-EM-ANDAMENTO/*`
- `//ORIENTACOES-CONCLUIDAS/*`

Para cada orientação:

1. Obtém nome e ID Lattes do orientado.
2. Localiza ou cria o indivíduo estudante.
3. Ignora orientação própria, em que orientador e estudante sejam o mesmo indivíduo.
4. Classifica o tipo de orientação.
5. Localiza o programa de pós-graduação.
6. Localiza ou cria a instituição.
7. Atualiza o registro existente ou cria uma nova orientação.

Tipos reconhecidos incluem graduação, iniciação científica, especialização, mestrado, doutorado e pós-doc, conforme `classificarOrientacao()`.

Para mestrado e doutorado, o programa só é associado quando curso e instituição do XML podem ser relacionados a um programa já cadastrado. Cursos homônimos em instituições diferentes não são associados automaticamente.

`orientacoes` recebe:

- Orientador;
- Estudante;
- Programa;
- Instituição;
- Tipo da orientação;
- Status atual ou concluído;
- Ano inicial ou final;
- Título.

## Produções

`LattesProductionImporter::importar()` lê produções bibliográficas, técnicas e artístico-culturais:

- `PRODUCAO-BIBLIOGRAFICA`
- `PRODUCAO-TECNICA`
- `PRODUCAO-ARTISTICA-CULTURAL`

Para cada produção:

1. Obtém título, ano, autores e atributos básicos.
2. Localiza ou cria uma fonte em `source`.
3. Gera um hash SHA-256 único.
4. Insere ou adiciona o registro em `producoes`.

Fontes são classificadas como periódico, evento ou livro conforme os dados de detalhamento existentes no XML.

## Projetos

`LattesProjectImporter::importar()` percorre todos os nós `PROJETO-DE-PESQUISA`.

Cada projeto recebe:

- Título;
- Descrição;
- Situação;
- Natureza;
- Ano inicial;
- Ano final;
- Integrantes;
- Dados completos em JSON;
- Hash SHA-256.

Quando o ano final não está informado, a situação é normalizada como `EM_ANDAMENTO`. Quando existe ano final ou aparece indicação de concluído/desativado, a situação vira `CONCLUIDO`.

## Registro do resultado

Em caso de sucesso, o usuário é redirecionado para `/person/{id}` com a mensagem:

```text
Informações pessoais e acadêmicas atualizadas pelo currículo Lattes.
```

O nome da pessoa, ORCID, e-mail, instituição, orientações, produções e projetos passam a estar disponíveis nas respectivas abas da página.

Em caso de falha:

- A exceção é registrada no log da aplicação;
- O usuário recebe o motivo específico da falha;
- Os arquivos temporários são excluídos;
- O fluxo termina com redirecionamento para `/person/{id}`.
