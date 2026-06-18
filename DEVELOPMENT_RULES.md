# Regras de Desenvolvimento Front-End - SGCT

### 4.1 Stack Tecnológica
* **Framework:** React 18+ (Vite) com TypeScript em modo Estrito (`strict: true`).
* **Gerenciamento de Estado Assíncrono:** TanStack Query (React Query) v5.
* **Estilização:** Tailwind CSS + Shadcn/ui.
* **Validação de Formulários:** React Hook Form + Zod (para validações de input schemas).

### 4.2 Convenções de Código e Componentização
* **Componentes Funcionais:** Prefira a sintaxe de `export function Componente() {}` em vez de arrow functions anônimas.
* **Tipagem Absoluta:** Proibido o uso do tipo `any`. Todas as respostas de API, DTOs e payloads de envio devem possuir interfaces TypeScript mapeadas em estrita concordância com o backend.
* **Componentes de UI Modificados:** Qualquer alteração em elementos de design do `src/components/ui/` deve ser feita via propriedades do Tailwind, mantendo a semântica de acessibilidade.

### 4.3 Segurança e Restrições de Negócio
* **Visibilidade de Dados Sensíveis (RN08):** Relatórios psicológicos, documentos técnicos e evoluções detalhadas de casos devem ser protegidos por condicionais baseadas no perfil do usuário (`user.perfil === 'CONSELHEIRO_TUTELAR'`). Nunca dependa apenas da ocultação visual; garanta que as rotas também estejam travadas.
* **Isolamento de Estado (RN01):** Certifique-se de que o contexto do `TenantContext` limpa completamente os caches do React Query e localStorage durante o logout ou troca de sessão, mitigando qualquer risco de contaminação cruzada de dados residuais em máquinas compartilhadas.
* **Janela de Retificação (VAL04 e VAL05):** O botão para remoção definitiva de linhas de tabela só é permitido em estados marcados explicitamente como "Rascunho". Para registros salvos, use obrigatoriamente a interface de *Inativação Lógica* com justificativa obrigatória.

### 4.4 Convenção de Testes
* **Testes de Componentes:** Uso de Vitest + React Testing Library para componentes críticos de lógica de interface (ex: Guardas de Rotas e Modais de validação).
* **Validação de Inputs:** Todos os esquemas do Zod que validam os formulários de cadastro de crianças (`VAL02 - Validação Escolar`) e encerramento de ocorrências (`VAL03`) devem possuir testes de unidade associados.