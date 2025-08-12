## Desafio Técnico - React Native Sênior: Lista e Cadastro de Notas e Recomendações Técnicas

Implemente a listagem de notas/recomendações do técnico agrícola e um formulário para criar/editar notas com categoria, título, descrição e imagens de evidência.

## Contexto

No dia a dia da granja, técnicos em campo registram observações/notas (situações do lote/granja) e recomendações (ações a serem feitas pelo produtor) para manter a rastreabilidade e comunicação com a corporação.

## Objetivo

- Criar duas telas:
    - **Listagem de Notas** (com filtro por categoria e campo de busca)
        - A lista possui um botão “+” para criar uma nota. Esse botão navega para o formulário de nota
    - **Formulário de Nota** criar/editar nota com anexos de imagens)
- Offline-first: Persistência de dados local que são enviados ao servidor apenas quando há conexão com a internet.

## Escopo funcional

- **Categorias das notas**: `annotation`, `recommendation`
    - Na tela deve ser exibido como “Nota” e “Recomendação”
- **Formulário**
    - Campos: categoria (select), título, descrição, imagens (0–5).
    - Regras de validação:
        - Descrição: obrigatória.
        - Título: obrigatório para `recommendation`; opcional para `annotation`;
        - Imagens: até 5 anexos
- **Listagem**
    - Mostrar cards com: categoria, título, início da descrição, data, miniaturas das imagens.
    - Filtro por categoria (todas | uma) e busca por texto (título/descrição).
    - Ordenação por data (mais recentes no topo).
    - Empty state.
- **Persistência**
    - Usar `AsyncStorage` (ou equivalente) para salvar notas localmente.
- **Imagens**
    - Usar `expo-image-picker` (ou similar) para câmera/galeria; persistir somente URIs.
- **Internacionalização**
    - PT-BR e EN (mínimo: labels, botões, mensagens de validação).
- **Acessibilidade**
    - `accessibilityLabel`/`testID` nos elementos interativos.
- Fluxos:
    - Criar nota → volta para a lista atualizada.
    - Tocar em uma nota → abre em modo editar (mesma tela do formulário).

## Requisitos técnicos

- React Native (Expo) + TypeScript.
- Navegação: React Navigation (stack simples).
- Arquitetura por componentes (Atomic Design leve): `atoms`, `molecules`, `organisms`, `scenes`.
- Estado local por hooks; se preferir, pode usar Redux Toolkit (não obrigatório).

## Modelo de dados (sugestão)

```tsx
export type NoteCategory = 'annotation' | 'recommendation' | 'occurrence';

export type Note = {
  id: string;
  category: NoteCategory;
  title?: string;
  description: string;
  images: { uri: string }[]; // máx. 5
  createdAt: string; // ISO
  updatedAt: string; // ISO
};

```

## Aceite (critérios objetivos)

- Criar/editar notas com validação conforme regras
- Anexar e remover imagens antes de salvar; visualizar miniaturas na lista
- Filtro por categoria e busca por texto funcionando
- Dados persistem após fechar e reabrir o app
- Deve ser possível trabalhar no app 100% offline
- Os dados devem ser persistidos no servidor quando conectado à internet
- Testes unitários básicos (validações do formulário) e 1 teste de componente do fluxo feliz de criação

## Entregáveis

- Abrir uma Pull Request neste repositório com:
    - `README` (setup, decisões, como trocar idioma, scripts)
    - Script para rodar: `yarn && yarn start` (Expo)
    - (Opcional) GIF curto mostrando: criar nota com imagens → ver na lista → editar
    - Cobertura mínima de testes no domínio/validação (exibir resultado)

Tempo estimado: até 1 dia (4–8h). Foque na qualidade do fluxo principal.
