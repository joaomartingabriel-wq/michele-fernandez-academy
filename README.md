# Michele Fernández Academy — Site

Site da **Michele Fernández Academy**, escola de cursos de estética e massoterapia.

| | |
|---|---|
| **Produção** | https://michelefernandezacademy.com |
| **Cliente** | Michele Fernández Academy |
| **Responsável** | Martin Base |
| **Status** | Em produção |

## Stack

- HTML, CSS e JavaScript puros, sem etapa de build
- [Decap CMS](https://decapcms.org/) para edição de conteúdo pelo painel
- Deploy automático a cada push na branch `main`

## Estrutura

```
index.html            Página principal
novo-hamburgo.html    Landing page local: curso em Novo Hamburgo/RS (SEO e Google Ads)
_data/site.json       Conteúdo editável pelo painel
admin/index.html      Painel de edição, acessível em /admin
admin/config.yml      Campos editáveis do painel
assets/               Logotipos
```

## Como editar o conteúdo

1. Acesse `https://michelefernandezacademy.com/admin` e faça login.
2. Edite os campos e salve.
3. O site republica automaticamente depois da publicação.

## Fluxo de trabalho

- `main` é a branch de produção: tudo o que entra nela vai ao ar.
- Mudanças de código entram por pull request.
- Brand kit, fotos, briefing e palavras-chave ficam no Google Drive, em `01_Agencia/01_Clientes/Michele Fernandez Academy`. Este repositório guarda só o código.
