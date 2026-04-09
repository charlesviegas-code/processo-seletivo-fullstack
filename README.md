# Teste Técnico Fullstack Pleno
**Tema:** Upload e visualização de PDF

## Objetivo
Avaliar a capacidade do candidato de implementar uma funcionalidade fullstack simples, mas realista, envolvendo:

- frontend com upload de arquivo
- integração com API
- backend para recebimento e armazenamento local
- retorno e consumo de recurso salvo
- organização do código
- clareza de raciocínio durante execução ao vivo

A parte bônus aprofunda o desafio com **entrega otimizada para visualização progressiva de PDF**.

---

## Estrutura do teste

### Parte 1 — Ao vivo
**Duração máxima:** 45 minutos  
**Formato:** online, com compartilhamento de tela e observação ao vivo

### Parte 2 — Bônus pós-teste
**Formato:** entrega assíncrona após a entrevista  
**Objetivo:** implementar visualização com suporte a carregamento parcial/streaming de PDF

---

## Enunciado para enviar ao candidato

### Cenário
Você deverá construir uma pequena aplicação fullstack que permita:

1. selecionar um arquivo PDF no frontend
2. enviar esse arquivo para uma API backend
3. salvar o arquivo em um diretório local no servidor
4. retornar uma referência do arquivo salvo
5. exibir o PDF enviado na interface

---

## Parte 1 — Desafio ao vivo

### Requisitos obrigatórios

#### Frontend
Crie uma tela simples que permita:

- selecionar um arquivo PDF
- enviar o arquivo para o backend
- exibir mensagens de carregamento, sucesso e erro
- após o upload com sucesso, mostrar o PDF enviado para visualização

#### Backend
Crie uma API que:

- receba o upload de um arquivo PDF
- valide que o arquivo enviado é um PDF
- salve o arquivo em diretório local
- devolva na resposta os dados necessários para que o frontend consiga visualizar o arquivo enviado

## Regras da parte ao vivo

- o candidato pode usar a stack com a qual tiver mais familiaridade
- o projeto pode ser simples, sem necessidade de autenticação
- não é necessário banco de dados
- o armazenamento pode ser somente em diretório local
- foco em funcionamento e clareza, não em acabamento visual
- pode usar bibliotecas prontas para upload e exibição básica
- não precisa implementar streaming nesta etapa

## O que será avaliado na parte ao vivo

- Capacidade de execução
- Organização técnica
- Conhecimento fullstack
- Comunicação
- Entrega funcional
- Organização do código

---

## Parte 2 — Bônus pós-teste

### Objetivo
Evoluir a solução para permitir a **visualização otimizada do PDF**, com suporte a **carregamento parcial** do arquivo.

### Enunciado do bônus
Implemente uma versão aprimorada da visualização do PDF, de forma que o arquivo possa ser servido de modo compatível com leitura progressiva/parcial, evitando a necessidade de carregar tudo de uma vez antes da exibição.

### O que é esperado no bônus

#### Backend
- endpoint de leitura do PDF com suporte a entrega parcial
- tratamento do header `Range`
- resposta adequada para leitura parcial do arquivo
- suporte a arquivos grandes de forma eficiente

#### Frontend
- visualização do PDF a partir do endpoint criado
- preferência por um visualizador que aproveite o carregamento progressivo
- tratamento básico de erro caso o PDF não exista ou a leitura falhe

## Entregáveis do bônus

O candidato deve enviar:

- código-fonte
- instruções para rodar
- breve explicação técnica com:
  - como implementou o streaming parcial
  - limitações da solução
  - como evoluiria isso em produção

## Prazo sugerido para o bônus

O bônus pode ser entregue em até 24 horas após a entrevista.  
Não esperamos uma solução de produção, mas sim uma implementação funcional e bem explicada.

Opcionalmente, você também pode comunicar desta forma:

> O bônus é opcional e deve consumir no máximo 1 a 2 horas de esforço.
