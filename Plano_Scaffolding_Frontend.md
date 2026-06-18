Com base no seu pedido, consolidei todo o planejamento do front-end em um documento principal estruturado na vertical.

Conforme sua diretriz, a **Seção 4: Draft de Rules Iniciais** foi extraída para um arquivo Markdown separado (`.cursorrules`). Abaixo, explico os motivos dessa separação e o nível de visibilidade recomendado antes de apresentar os conteúdos.

---

### Justificativa de Separação do Artefato

* **Arquivo Separado:** `.cursorrules` (Conteúdo da Seção 4)
* **Por que está separado?** O arquivo `.cursorrules` (ou `.clinerules`) é um padrão técnico interpretado nativamente por assistentes de IA e IDEs de desenvolvimento (como Cursor, VS Code com Claude Dev/Cline, etc.). Mantê-lo isolado na raiz do projeto garante que a IA compreenda e aplique as regras de forma automatizada a cada refatoração ou criação de componente, sem que o desenvolvedor precise redigitar as premissas.
* **Visibilidade:** **Apenas no Front-end.** Este arquivo deve residir especificamente na raiz do repositório/diretório do front-end (`sgct-frontend/.cursorrules`), pois suas instruções de stack (Vite, React, Tailwind), validações do Zod e regras de UI são exclusivas para o contexto client-side, diferindo das regras já criadas para o backend em .NET.

---

# Arquivo 1: Documento Principal de Scaffolding Front-End

```markdown
# Plano de Scaffolding Front-End e Diretrizes
## Sistema de Gestão do Conselho Tutelar (SGCT)

Este documento centraliza o planejamento do scaffolding inicial, a estrutura de diretórios, a finalidade dos arquivos base e as regras de desenvolvimento do ecossistema front-end do SGCT, com base no Documento de Requisitos Funcionais (FRD) e no Documento de Arquitetura Técnica (TAD).

---

## Seção 1: Plano de Scaffolding

O objetivo deste plano é estabelecer uma base front-end resiliente, focada na experiência do usuário do Conselho Tutelar e blindada contra vazamentos de dados na camada de apresentação.

### 1.1 Estratégia de Criação
Adotaremos o **React (com TypeScript)** inicializado via **Vite**. O gerenciamento de estado e requisições HTTP será centralizado usando **TanStack Query (React Query)**, devido ao suporte nativo a cache, controle de retries e invalidação de estados, com **Axios** para o cliente HTTP subjacente. Para a interface, utilizaremos **Tailwind CSS + Shadcn/ui** por permitirem alta customização sem acoplamento a bibliotecas de componentes rígidas.

### 1.2 Escolhas de Design & Trade-offs
* **Gerenciamento de Estado de Autenticação/Tenant:** Centralizado via Context API do React combinado com armazenamento seguro em memória (e tokens armazenados em cookies HTTP-Only no backend, quando possível). O `TenantId` e o `Perfil` do usuário serão injetados dinamicamente em um interceptor global do Axios.
* **Estilização e Componentização:**
    * *Opção Escolhida:* Tailwind CSS + Shadcn/ui.
    * *Trade-off:* Exige uma configuração inicial ligeiramente maior que bibliotecas prontas (como Chakra UI ou Material UI), mas entrega um bundle final extremamente leve e código-fonte totalmente aberto para auditoria visual e customizações específicas de acessibilidade para as prefeituras.
* **Tratamento de Exclusões Lógicas (VAL05):** O frontend deve banir o botão tradicional de "Excluir" para registros definitivos. Telas de listagem acionarão exclusivamente o fluxo de "Inativação", forçando a abertura de um modal obrigatório com campo de texto para justificativa.

---

## Seção 2: Estrutura de Diretórios Recomendada

Abaixo está a árvore de diretórios proposta para o front-end, priorizando a separação por domínios de negócio e isolando os componentes de infraestrutura (como clientes de API e hooks globais):

```text
sgct-frontend/
├── .github/
│   └── workflows/
│       └── fe-ci-cd.yml           # Pipeline de build e validação de lint
├── .cursorrules                   # Arquivo de regras para IA / IDE (Front-end)
├── src/
│   ├── assets/                    # Logos, imagens e ícones estáticos
│   ├── components/                # Componentes globais e reutilizáveis (UI)
│   │   ├── ui/                    # Botões, inputs, modais (Shadcn)
│   │   └── feedback/              # Alerts, Spinners, Skeletons de carregamento
│   ├── context/                   # Contextos globais (AuthContext, TenantContext)
│   ├── features/                  # Módulos organizados por Domínio do FRD
│   │   ├── auth/                  # Login e recuperação de acesso
│   │   ├── prontuarios/           # Cadastro de Família e Histórico (Fluxo 1 e 5)
│   │   ├── ocorrencias/           # Abertura, Evoluções e Encerramento (Fluxo 2, 3 e 6)
│   │   └── administrativo/        # Telas exclusivas do Administrador da Prefeitura
│   ├── hooks/                     # Hooks customizados globais (ex: useDebounce)
│   ├── lib/                       # Configurações de bibliotecas (axios.ts, query-client.ts)
│   ├── routes/                    # Configuração de rotas e Guardas de Segurança
│   ├── services/                  # Contratos de tipos e chamadas de API genéricas
│   ├── utils/                     # Formatadores de texto, validadores (CPF/RG)
│   ├── App.tsx                    # Componente raiz
│   ├── main.tsx                   # Ponto de entrada do React
│   └── index.css                  # Estilos globais e diretivas Tailwind
├── tailwind.config.js             # Configuração do Tailwind CSS
├── tsconfig.json                  # Configuração estrita do TypeScript
└── vite.config.ts                 # Configuração do Vite (Bundler)

```

---

## Seção 3: Arquivos Base e Finalidade

Para iniciar o boilerplate garantindo o cumprimento dos requisitos de auditoria, tratamento de erros e restrições de perfil, os seguintes arquivos estruturais devem ser criados:

| Local / Arquivo | Finalidade |
| --- | --- |
| `src/lib/axios.ts` | Configura o cliente HTTP com interceptores automáticos para injetar o header `X-Tenant-ID` e capturar erros globais (como tokens expirados ou falhas de rede). |
| `src/routes/ProtectedRoute.tsx` | Componente de guarda de rotas que avalia as permissões do usuário. Bloqueia o acesso de Auxiliares Administrativos a dados sensíveis e impede Administradores de visualizarem prontuários. |
| `src/context/TenantContext.tsx` | Gerencia o estado do Tenant atual (Município), garantindo que a interface mude identidades visuais básicas (como brasão do município) e configure corretamente o contexto da API. |
| `src/components/feedback/ErrorBoundary.tsx` | Interceptador de falhas de renderização do React para evitar que quebras de interface exponham stack traces técnicos ao usuário final. |
| `src/features/ocorrencias/components/InativacaoModal.tsx` | Componente padrão e imutável de modal para exclusão lógica, garantindo que nenhuma inativação ocorra sem o preenchimento da justificativa exigida em `VAL05`. |

---

## Seção 4: Draft de Rules Iniciais

*(Conteúdo movido para o arquivo específico `DEVELOPMENT_RULES.md` na raiz sgct-frontend para consumo automatizado de IAs e IDEs).*

---

## Seção 5: Próximos Passos Recomendados

Para materializar esta estrutura de forma limpa e coordenada com o time de engenharia do backend, siga a seguinte ordem cronológica de execução:

1. **Inicialização do Boilerplate Base:** Executar o scaffolding via CLI do Vite com o template do TypeScript (`npm create vite@latest sgct-frontend -- --template react-ts`) e instalar as dependências de roteamento e estilo (Tailwind).
2. **Configuração Estrita de Tipos e Linters:** Configurar o `tsconfig.json` para bloquear compilações com variáveis não utilizadas ou tipos implícitos, e estruturar as regras do ESLint/Prettier.
3. **Implementação da Camada de Segurança Client-Side:** Codificar o interceptor do Axios (`axios.ts`) e o componente de rotas protegidas (`ProtectedRoute.tsx`). Validar o comportamento tentando acessar rotas simuladas sem um token ativo ou com perfis inválidos antes de iniciar o desenvolvimento das telas de negócio.

```

 