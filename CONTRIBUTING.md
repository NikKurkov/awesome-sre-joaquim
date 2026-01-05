# Guia de Contribuição

Obrigado por considerar contribuir para o Awesome SRE! 🎉

## Como Contribuir

### Adicionando um Novo Recurso

1. **Fork** o repositório
2. **Clone** seu fork: `git clone https://github.com/seu-usuario/awesome-sre.git`
3. **Crie uma branch**: `git checkout -b adiciona-novo-recurso`
4. **Adicione** seu recurso seguindo as diretrizes abaixo
5. **Commit**: `git commit -am 'Adiciona [nome do recurso]'`
6. **Push**: `git push origin adiciona-novo-recurso`
7. **Crie um Pull Request**

## Diretrizes de Qualidade

### Critérios para Inclusão

✅ **O recurso deve:**
- Ser **gratuito** ou ter um tier gratuito significativo
- Ser **open source** (preferencialmente)
- Estar **ativo** e mantido (atualizado nos últimos 2 anos)
- Ser **relevante** para Site Reliability Engineering
- Ter **documentação** adequada
- Ser **estável** e confiável

❌ **Não será aceito:**
- Conteúdo pago sem versão gratuita
- Produtos abandonados ou deprecated
- Spam ou auto-promoção excessiva
- Conteúdo duplicado
- Links quebrados

### Formato do Link

```markdown
- [Nome do Recurso](URL) - Descrição breve e clara
```

#### Exemplos:

**Bom:**
```markdown
- [Prometheus](https://prometheus.io/) - Sistema de monitoramento e alertas open-source
```

**Ruim:**
```markdown
- [Prometheus](https://prometheus.io/) - É uma ferramenta muito boa que você deveria usar para monitoramento porque ela é incrível e todo mundo usa
```

### Formatação

- Use **links descritivos** (não URLs cruas)
- Adicione um **emoji 📹** para vídeos
- Adicione **🌟** para recursos especialmente recomendados
- Mantenha descrições **curtas** (< 100 caracteres)
- Use **português brasileiro** para descrições
- Links devem ser em **HTTPS** quando disponível

### Categorias

Adicione recursos na categoria mais apropriada. Se não existir uma categoria adequada, sugira uma nova no PR.

### Organização

- Novos recursos devem ser adicionados **ao final** da lista na categoria
- Mantenha a **ordem alfabética** quando apropriado
- Use **sub-categorias** quando necessário

## Verificação de Links

Antes de submeter, verifique se todos os links estão funcionando:

```bash
# Usando markdown-link-check
npm install -g markdown-link-check
markdown-link-check README.md
```

## Pull Request

### Título do PR
Use um título descritivo:
- `Adiciona [Nome do Recurso] na seção [Categoria]`
- `Corrige link quebrado em [Seção]`
- `Atualiza descrição de [Recurso]`

### Descrição do PR
Inclua:
- **O que** você está adicionando/modificando
- **Por que** esse recurso é valioso para a comunidade SRE
- **Link** para o recurso (se aplicável)

### Checklist do PR

- [ ] Li as diretrizes de contribuição
- [ ] O recurso é gratuito ou tem tier gratuito
- [ ] Verifiquei que o link está funcionando
- [ ] A descrição está clara e concisa
- [ ] Adicionei na categoria correta
- [ ] O formato segue o padrão do projeto

## Reportando Problemas

### Links Quebrados
Se encontrar um link quebrado:
1. Abra uma **Issue** com o título: `Link quebrado: [Nome do Recurso]`
2. Inclua o link quebrado e a seção onde ele está
3. Se possível, sugira um link alternativo

### Sugestões
Para sugerir melhorias:
1. Abra uma **Issue** com o título: `Sugestão: [Sua Sugestão]`
2. Descreva claramente sua sugestão
3. Explique o benefício para a comunidade

## Código de Conduta

- Seja **respeitoso** e **construtivo**
- Valorize **diversidade** e **inclusão**
- Mantenha discussões **focadas** e **produtivas**
- Aceite feedback **graciosamente**

## Dúvidas?

Se tiver dúvidas sobre como contribuir, abra uma Issue com o label `question`.

---

Obrigado por ajudar a tornar este recurso melhor para toda a comunidade SRE! 🚀
