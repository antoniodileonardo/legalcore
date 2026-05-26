# Fase 1 — WebDirect-ready

> **Objetivo:** transformar o LegalCore (herdado do GuaLAB, desktop-first) em um sistema que rode com qualidade de produto em WebDirect, mantendo o cliente FileMaker e o FM Go funcionando. Trabalho de **um desenvolvedor solo** Claris certificado.

## Sumário

- **Estimativa total:** 100–130 horas úteis (~3–4 semanas em tempo integral)
- **15 tarefas** organizadas em 4 ondas
- **Critério de saída da Fase 1:** um usuário consegue logar via browser (Safari/Chrome/Edge), fazer o ciclo completo de TS, abrir um caso prospect, mudar status e consultar GESC sem precisar do cliente FileMaker ou de janelas flutuantes

---

## Pré-requisitos

1. **FileMaker Server 21+** instalado no VPS Digital Ocean com licença WebDirect ativa
2. **Backup completo** dos dois arquivos (`LegalCore_UI.fmp12` e `LegalCore_Data.fmp12`) antes de cada onda
3. **Branch de trabalho:** trabalhar em cópias `*_dev.fmp12` apontando para um clone do DATA com **subset** de 100 clientes / 1000 casos / 5000 TS — performance em 255k linhas mascara bugs que aparecem em datasets menores e vice-versa
4. **Conta SMTP de teste** (Mailtrap, MailHog ou Brevo) para validar emails server-side antes de apontar para SMTP de produção
5. **Set de privilégio `LC_WebDirect`** novo, distinto do `[Full Access]`, para simular um usuário comum

---

## Mapa de dependências

```
T01 ──┬── T02 ──┬── T03
      │        ├── T14
      │        └── T16
      └── T05 ──┬── T06 ── T07
                ├── T08 ── T15
                ├── T09
                └── T10
T04 ──┬── T11 ── T03
      └── T05

T12 depende de T05
T13 depende de tudo
```

---

## Onda 1 — Fundação (≈ 16–22h)

### T01. Custom function `lc_Platform` para detecção de cliente
**Prioridade:** Alta · **Estimativa:** 1–2h · **Depende de:** —

**Por quê:** hoje o `PatternCount(Get(ApplicationVersion); "WebDirect")` está espalhado em vários scripts (`acesso`, `mobile_access`) e cada um interpreta diferente. Sem ponto único de verdade, qualquer mudança vira caça em árvore.

**O que mudar:** criar uma custom function em `LegalCore_UI`:

```filemaker
// lc_Platform()
// Retorna: "FM" | "FMS" | "WebDirect" | "Go" | "GoIPad" | "Desconhecido"
Let ([
    v   = Get ( ApplicationVersion );
    isWD  = PatternCount ( v ; "WebDirect" ) > 0;
    isGo  = PatternCount ( v ; "Go" ) > 0;
    isIPad = PatternCount ( Get ( SystemPlatform ) ; "iPad" ) > 0;
    isFMS = PatternCount ( v ; "Server" ) > 0
];
    Case (
        isWD   ; "WebDirect" ;
        isGo and isIPad ; "GoIPad" ;
        isGo   ; "Go" ;
        isFMS  ; "FMS" ;
        PatternCount ( v ; "Pro" ) ; "FM" ;
        "Desconhecido"
    )
)
```

E uma irmã para responsividade:

```filemaker
// lc_Breakpoint()
// Retorna: "xs" (<768) | "sm" (<1024) | "md" (<1440) | "lg" (>=1440)
Let ( w = Get ( WindowWidth );
    Case (
        w < 768 ; "xs" ;
        w < 1024 ; "sm" ;
        w < 1440 ; "md" ;
        "lg"
    )
)
```

**Definition of Done:** `Mostrar caixa de diálogo personalizada [ lc_Platform() & " " & lc_Breakpoint() ]` retorna coerente em FM Pro, WD (Chrome) e FM Go.

---

### T04. Tabela `TENANT_CONFIG` + hardcodes removidos
**Prioridade:** Alta · **Estimativa:** 4–6h · **Depende de:** —

**Por quê:** scripts citam `financeiro@guarnera.com.br`, `dmiranda@guarnera.com.br` e o nome "GuaLAB". Não dá para vender SaaS white-label assim. Mesmo que o produto inicialmente atenda só o Guarnera, **toda variável externa precisa estar em uma tabela**.

**O que mudar:**

1. Em `LegalCore_Data`, criar tabela `TENANT_CONFIG` (singleton por arquivo — para multi-tenant via arquivo-por-cliente):

| Campo | Tipo | Exemplo |
|---|---|---|
| `__pkTenantID` | Number, auto-enter | 1 |
| `nome_escritorio` | Text | "Guarnera Advogados" |
| `nome_produto` | Text | "LegalCore" (white-label) |
| `email_financeiro` | Text | `financeiro@guarnera.com.br` |
| `email_juridico` | Text | — |
| `smtp_host` | Text | `smtp.sendgrid.net` |
| `smtp_port` | Number | 587 |
| `smtp_user` | Text | — |
| `smtp_password` | Text (criptografado via `CryptEncrypt`) | — |
| `logo_principal` | Container | — |
| `cor_primaria` | Text (hex) | `#C5A572` |
| `idioma_padrao` | Text | `pt-BR` |
| `moedas_aceitas` | Text (return-separated) | `R$¶€¶US$` |
| `case_interno_id` | Text | `00000` |

2. **Buscar e substituir** em **todos** os scripts:

```filemaker
// ANTES (script "acesso"):
Definir variável [ $email3; Valor: "financeiro@guarnera.com.br" ]

// DEPOIS:
Definir variável [ $email3; Valor: TENANT_CONFIG::email_financeiro ]
```

Use o **DDR** (Database Design Report → HTML) para mapear referências hardcoded antes de mexer.

3. Adicionar uma **TO global** `TENANT` (relação cartesiana com a tabela GLOBAL do UI) acessível em qualquer layout.

**DoD:** grep no DDR não acha nenhuma string `guarnera` em script, calculation ou layout.

---

### T05. Theme + breakpoints + biblioteca de estilos
**Prioridade:** Alta · **Estimativa:** 8–12h · **Depende de:** T01

**Por quê:** WebDirect renderiza CSS, não pixels. Cada estilo nomeado vira regra CSS reutilizável; cada estilo inline vira `<span style=…>` solto, pesado e inconsistente. Sem uma biblioteca de estilos, refazer 4 telas vai virar 400 ajustes manuais.

**O que mudar:**

1. **Criar theme `LegalCore`** baseado no manual de marca (Pantone 872 C dourado, fundo escuro, Montserrat). Cores como CSS custom-equivalent:
   - `--lc-bg`: `#0E0E10`
   - `--lc-surface`: `#1A1A1E`
   - `--lc-gold`: `#C5A572`
   - `--lc-text`: `#F2EFE6`
   - `--lc-muted`: `#8A8A8A`

2. **Estilos nomeados** (no Inspector → painel Estilos → "Salvar como novo estilo"):
   - Tipografia: `heading-xl`, `heading-md`, `body`, `caption`, `link`
   - Botões: `btn-primary` (44px altura), `btn-ghost`, `btn-danger`
   - Inputs: `input-default`, `input-readonly`
   - Cards: `card-surface`, `card-elevated`

3. **Touch targets ≥ 44×44px** em todos os botões (regra WCAG / Apple HIG, mas valha para WD também — usuário frequentemente em iPad).

4. **Evitar hover-only**: tooltips só aparecem em desktop; toda informação importante precisa estar visível ou em tap.

**DoD:** theme aplicado, salvo, exportado (`.xml`) e versionado em `/docs/theme/LegalCore.xml`.

---

## Onda 2 — Scripts de entrada (≈ 14–20h)

### T02. Refatorar script `acesso` em sub-scripts por plataforma
**Prioridade:** Alta · **Estimativa:** 4–6h · **Depende de:** T01

**Por quê:** o `acesso` atual mistura zoom, redimensionamento de janela, loop de lembretes via Outlook e abertura de janela flutuante. Cada uma dessas chamadas falha ou é ignorada em WD. Precisa virar um **router**.

**O que mudar:**

```filemaker
# Script: acesso (master)
Definir variável [ $$platform; Valor: lc_Platform() ]
Definir variável [ $$account; Valor: Get ( AccountName ) ]
Definir variável [ $$id_user; Valor: ExecuteSQL (
    "SELECT ID FROM atores WHERE login_userid = ?" ; "" ; "" ; $$account ) ]
Definir variável [ $$set_priv; Valor: Get ( AccountPrivilegeSetName ) ]
Definir variável [ $$ano;  Valor: Year ( Get ( CurrentDate ) ) ]
Definir variável [ $$mes;  Valor: MonthName ( Get ( CurrentDate ) ) ]

# Guardião de identidade (mantido)
If [ IsEmpty ( $$id_user ) and $$account ≠ "Admin" ]
    Realizar script [ "acesso_login_invalido" ]
End If

# Router
If [ $$platform = "FM" ]
    Realizar script [ "acesso_FM" ]
Else If [ $$platform = "WebDirect" ]
    Realizar script [ "acesso_WD" ]
Else If [ $$platform = "Go" or $$platform = "GoIPad" ]
    Realizar script [ "mobile_access" ]
End If
```

Cada sub-script:

**`acesso_FM`** — fica com o que existe hoje: zoom 100/75%, redimensionar janela, bloquear menu, abrir janela flutuante do TO DO LIST.

**`acesso_WD`** — sem janela, sem zoom, sem bloqueio de menu (browser controla):

```filemaker
# Script: acesso_WD
Ir para layout [ "Home_WD" (PG_GLOBALI) ]
# WD não precisa de janelas adicionais; o TO DO LIST vira painel embutido (ver T07)
Definir campo [ PG_GLOBALI::g_show_todo; 1 ]
Atualizar janela [ Liberar resultados de associação em cache ]
```

**Crítico:** **remover** o `Mostrar caixa de diálogo personalizada [ "Acesso via WebDirect." ]` do script atual. Avisar o usuário toda vez que ele entra é hostil.

**DoD:** logar em WD vai direto para `Home_WD` sem alert, sem janela flutuante, sem `Mover/redimensionar janela` (erro silencioso em WD mas confunde no debug).

---

### T14. Gestão de sessão WebDirect
**Prioridade:** Média · **Estimativa:** 2–4h · **Depende de:** T02

**Por quê:** sessões WD consomem licença. Sem expiração ativa, um usuário que fecha a aba sem logout deixa a sessão pendurada até o timeout do servidor (default 15min). Em SaaS isso é dinheiro.

**O que mudar:**

1. No FM Server Admin Console: ajustar **Session timeout** WebDirect para 10min de inatividade.
2. Em `acesso_WD`, schedular auto-logout via OnTimer:
   ```filemaker
   Instalar OnTimer Script [ "logout_inatividade" ; Intervalo: 480 ]  // 8 min
   ```
   E o script `logout_inatividade` mostra aviso "Sua sessão expira em 2 minutos" com botão "Continuar" que dá `Reset` no timer.
3. Botão **Sair** explícito em todo layout principal, executando `Sair do aplicativo` (em WD = logout + close session).

**DoD:** fechar a aba ou ficar 10min inativo libera a sessão (verificável no FM Server Admin Console → Connections).

---

### T16. Privilege set `LC_WebDirect`
**Prioridade:** Média · **Estimativa:** 2h · **Depende de:** T02

**Por quê:** hoje o sistema é testado com `[Full Access]`. Em produção SaaS o usuário comum não pode rodar `Realizar script no servidor` arbitrário, não pode editar Database Manage, e WebDirect tem limites distintos (não pode usar plugins client-side, por exemplo).

**O que mudar:**

1. Criar `LC_WebDirect` em File → Manage → Security → Privilege Sets:
   - Records: por TO, com acesso `Records via this privilege set` para CASOS/TS/CADASTRO etc, **negado** para `_LEMBRETE` (vai virar server-only)
   - Layouts: `Modifiable` apenas nos layouts `_WD`
   - Scripts: só os roteadores e sub-scripts `_WD`/`_compartilhado`
   - Extended Privileges: marcar `fmwebdirect`
2. Criar account de teste `dev_user_wd` com essa privilege set e validar todos os fluxos da Fase 1 logado nela.

**DoD:** todos os smoke tests da T13 passam logado como `dev_user_wd`.

---

## Onda 3 — Email server-side (≈ 10–14h)

### T11. Substituir `Send Mail [client]` por SMTP server-side
**Prioridade:** Alta · **Estimativa:** 4–6h · **Depende de:** T04

**Por quê:** o `acesso` chama `Enviar e-mail [Enviar por Cliente de e-mail]` (Outlook). Em WD o usuário não tem Outlook. Em servidor server-side script idem. SMTP é a única saída.

**O que mudar:** envolver toda chamada de email em um wrapper único:

```filemaker
# Script: util_enviar_email ( $params como JSON )
# $params = JSONSetElement ( "{}" ;
#     [ "para"     ; $email_destino ; JSONString ];
#     [ "assunto"  ; $assunto ; JSONString ];
#     [ "corpo"    ; $corpo ; JSONString ];
#     [ "anexo"    ; $caminho_anexo ; JSONString ]
# )

Definir variável [ $j; Valor: Get ( ScriptParameter ) ]
Definir variável [ $para; Valor: JSONGetElement ( $j ; "para" ) ]
Definir variável [ $assunto; Valor: JSONGetElement ( $j ; "assunto" ) ]
Definir variável [ $corpo; Valor: JSONGetElement ( $j ; "corpo" ) ]

Enviar e-mail [
    Enviar via SMTP Server;
    Servidor SMTP: TENANT_CONFIG::smtp_host;
    Porta: TENANT_CONFIG::smtp_port;
    Autenticação: TENANT_CONFIG::smtp_user / CryptDecrypt ( TENANT_CONFIG::smtp_password ; $$secret );
    De: TENANT_CONFIG::email_remetente_padrao;
    Para: $para;
    Assunto: $assunto;
    Mensagem: $corpo;
    Sem caixa de diálogo
]

Sair do script [ Resultado do texto: Get ( UltimaErro ) ]
```

Toda chamada antiga (`acesso`, `comit_processos`, `cobrar`, `recibo` — ver `/referencia/scripts`) vira:

```filemaker
Realizar script [ "util_enviar_email" ;
    Parâmetro: JSONSetElement ( "{}" ;
        [ "para" ; $email ; JSONString ] ;
        [ "assunto" ; "LegalCore - Lembrete " & $objeto ; JSONString ] ;
        [ "corpo" ; $crm & " caso N° " & $caso & ¶ & $lembrete ; JSONString ]
    )
]
```

**DoD:** com SMTP de teste (Mailtrap) apontado em TENANT_CONFIG, qualquer dos scripts originais que mandava email continua mandando, agora sem depender de cliente.

---

### T03. Mover loop de lembretes para schedule do FM Server
**Prioridade:** Alta · **Estimativa:** 6–8h · **Depende de:** T02, T11

**Por quê:** o script `acesso` faz hoje:

```filemaker
Loop
    If [ Get ( CurrentDate ) = _LEMBRETE::data ]
        Enviar e-mail [ Enviar por Cliente de e-mail; ... ]
    End If
    Ir para registro [ Próximo; Sair depois do último ]
End Loop
```

Isso roda **toda vez que cada usuário loga**. Se 10 advogados logam às 9h, o mesmo lembrete vai 10x. E em WD esse loop trava a sessão por segundos.

**O que mudar:**

1. Criar script **`server_processar_lembretes`** que roda no contexto do servidor (Realizar script no servidor):

```filemaker
# Script: server_processar_lembretes
# Compatibilidade: apenas FMS

Ir para layout [ "srv_LEMBRETE" (_LEMBRETE) ]
Realizar busca [ Especificada;
    Critério: _LEMBRETE::data: "=" & Get ( CurrentDate )
              and _LEMBRETE::status_envio: "pendente"
]

If [ Get ( FoundCount ) = 0 ]
    Sair do script [ Resultado: "nenhum lembrete hoje" ]
End If

Loop
    Definir variável [ $email_dest;
        Valor: ExecuteSQL (
            "SELECT email FROM utenti_ATORES WHERE ID = ?"
            ; "" ; "" ; lembrete_CASOS::_fkAtoresID ) ]

    Realizar script [ "util_enviar_email" ;
        Parâmetro: JSONSetElement ( "{}" ;
            [ "para" ; $email_dest ; JSONString ] ;
            [ "cco"  ; TENANT_CONFIG::email_financeiro ; JSONString ] ;
            [ "assunto" ;
                TENANT_CONFIG::nome_produto & " - Lembrete "
                & _LEMBRETE::objeto & " " & lembrete_casos_CRM::Razão_Sociale_Nome
                & " caso N° " & lembrete_CASOS::Caso
              ; JSONString ] ;
            [ "corpo" ; _LEMBRETE::lembrete ; JSONString ]
        )
    ]

    # Marcar como enviado para idempotência
    Definir campo [ _LEMBRETE::status_envio; "enviado" ]
    Definir campo [ _LEMBRETE::ts_envio; Get ( CurrentTimestamp ) ]
    Confirmar registros [ Sem caixa de diálogo ]

    Ir para registro [ Próximo; Sair depois do último ]
End Loop
```

2. **Adicionar 2 campos** em `_LEMBRETE`: `status_envio` (pendente/enviado/erro), `ts_envio` (timestamp).

3. No FM Server Admin Console → Schedules: criar schedule **diário às 7:30 BRT** executando `server_processar_lembretes`. Conta `[Server Account]` com privilege set específico que pode acessar `_LEMBRETE` (sem ser Full Access).

4. **Remover** o bloco `#FUNÇÃO LEMBRETE` inteiro do script `acesso` (linhas 60–96 do PDF).

**DoD:** desligar todos os clientes às 7:31 e verificar que os lembretes do dia foram enviados pelo servidor com `status_envio = "enviado"`.

---

## Onda 4 — Layouts responsivos (≈ 50–70h)

### T06. `Home_WD` responsivo
**Prioridade:** Alta · **Estimativa:** 8–12h · **Depende de:** T05

**Por quê:** a Home atual (vista no `cadastro.pdf`) tem barra superior com 7 itens fixos + iframe da home institucional do Guarnera. Em 768px de largura aquilo quebra completamente.

**O que mudar:**

1. Criar layout `Home_WD` (Form view, baseado em `GLOBAL`).
2. **Largura: anchored** ao right edge da janela; usar `Inspector → Position → Autosizing` (anchors top/left/right) para todo componente da barra superior.
3. **Em <768px (xs)**: barra colapsa em menu hambúrguer (botão único que abre um popover com os 7 itens). Use Slide Control invisível com OnObjectEnter para mostrar/esconder.
4. **Remover o iframe do site institucional do Guarnera** — esse iframe puxa `guarnera.com.br` hardcoded e visualmente confunde o produto. Substituir por painel de KPIs (casos do dia, TS hoje, pendências) lendo de `TENANT_CONFIG::nome_escritorio` para personalizar.
5. Botão **+TS** vira FAB (Floating Action Button) fixo no canto inferior direito em mobile.

**Estrutura de objetos sugerida:**

```
Home_WD
├── header (anchor: top+left+right)
│   ├── logo (TENANT_CONFIG::logo_principal)
│   ├── nav-bar (Hide When lc_Breakpoint() = "xs")
│   └── nav-hamburguer (Hide When lc_Breakpoint() ≠ "xs")
├── main (anchor: all sides)
│   ├── card-todo (T07)
│   ├── card-kpis
│   └── card-atalhos
└── fab-novo-ts (Hide When lc_Breakpoint() = "lg")
```

**DoD:** Home renderiza igualmente em Safari iPad portrait (768×1024), Chrome desktop (1920×1080) e WebDirect em iPhone (375×812).

---

### T07. TO DO LIST como painel embutido
**Prioridade:** Alta · **Estimativa:** 4–6h · **Depende de:** T06

**Por quê:** hoje em `acesso` se faz:

```filemaker
Nova janela [
    Estilo: Documento flutuante;
    Nome: "TO DO LIST";
    Usando layout: "to_do_list_ator" (todolist_ATORES);
    Topo: 100; Esquerda: 700; ...
    Esmaecer janela pai: Não;
    Barras de ferramentas: Não
]
```

Em WD, "documento flutuante" abre como **modal nova aba** ou simplesmente é ignorado em algumas versões. Em qualquer caso, **não é flutuante**.

**O que mudar:** duas opções, recomendo a (a):

**(a) Painel embutido na Home_WD**
- Adicionar um Slide Control no layout `Home_WD` com 1 slide visível por padrão exibindo o portal de TO DO filtrado por `$$id_user`.
- Botão `Card window` para versão expandida em desktop.

**(b) Card Window (funciona em WD a partir do 18)**
```filemaker
Nova janela [
    Estilo: Cartão;
    Nome: "TO DO LIST";
    Usando layout: "to_do_list_ator_WD";
    Largura: 600; Altura: 500
]
```
Card window é modal-like e funciona em WD. Aceita botão de fechar nativo.

Em ambos os casos, o filtro `todolist_ATORES::g_ator = $$id_user` continua igual.

**DoD:** TO DO LIST aparece na Home em todos os browsers; clicar em item navega para Ficha do Caso correspondente.

---

### T08. GESC responsivo
**Prioridade:** Alta · **Estimativa:** 12–16h · **Depende de:** T05

**Por quê:** o GESC (ver `gesc.pdf`) hoje tem **dois grids horizontais simultâneos** (Casos em andamento + Cobranças), cada um com filtro por sócio na faixa horizontal. Em 1024px isso ainda cabe. Abaixo, quebra. Além disso, pelo volume real (5.499 casos), há possíveis portais aninhados que vão arrastar performance em WD.

**O que mudar:**

1. **Separar em 2 layouts** (`GESC_Casos_WD`, `GESC_Cobranças_WD`) com tabs entre eles em vez de scroll vertical infinito.
2. **Filtros laterais em <1024px**: viram drawer/sheet (Slide Control oculto que abre por botão).
3. **List view** em vez de portal em mobile (List view é nativamente responsiva no FM 21).
4. **ExecuteSQL para contagens** em vez de relacionamentos cartesiano-filtrados (mais rápido em WD):
   ```filemaker
   // ANTES (portal não filtrado):
   Count ( gesc_CASOS::__pkCasosID )
   // DEPOIS:
   ExecuteSQL (
       "SELECT COUNT(*) FROM CASOS
        WHERE _fkAtoresID = ? AND status_id = ?"
       ; "" ; "" ; $$id_user ; $status_filtro )
   ```
5. **Paginação** quando found set > 500: botão "Carregar mais 100" em vez de mostrar tudo.

**Riscos:** mudar de portal para List view obriga reescrever a lógica de ação por linha (Edit/Excluir agora via OnRecordLoad ou OnLayoutEnter). Aloque buffer.

**DoD:** GESC carrega em <2s no found set padrão (todos os casos do usuário) em conexão WD 4G simulada.

---

### T09. Ficha Cliente responsiva
**Prioridade:** Alta · **Estimativa:** 12–16h · **Depende de:** T05

**Por quê:** layout atual tem 7 abas (Propostas, Financeiro, Recibos, Notas de despesas, Ficha de despesa, Bancos, Contatos) + cabeçalho denso + setas de navegação entre empresas do grupo. Em <1024 as abas viram inacessíveis.

**O que mudar:**

1. **Tabs horizontais responsivas**: usar Tab Control com `Behavior → Tabs accessible by` = `Click only`. Em mobile, transformar em **accordion vertical** via condicional Hide When.
2. **Cabeçalho compacto em mobile**: razão social + grupo apenas; CNPJ/endereço acessíveis via "Mais detalhes" (Card window).
3. **Portal de propostas vira List view** (mesmo argumento de T08).
4. **Navegação entre empresas do grupo**: o `< >` no canto direito vira swipe gesture em mobile (não nativo no FM mas dá pra simular com OnObjectKeystroke / OnRecordLoad).

**DoD:** ciclo abrir Ficha → trocar aba → editar campo → salvar → voltar funciona em iPhone 13 em Safari.

---

### T10. Ficha do Caso responsiva
**Prioridade:** Alta · **Estimativa:** 12–16h · **Depende de:** T05

**Por quê:** a Ficha do Caso (ver `cadastro.pdf` página 3 e `STATUS_CASOS.pdf` página 3) é o layout mais denso do sistema: status, AEN, executor, ADV responsável, valor bruto/líquido, info confiança, sinal, datas (envio/aceitação/entrega), nome do caso, descrição, sub-tabs (To Do List/Time Sheet/Financeiro/Recibos/Ficha de despesa). É também a tela mais usada — qualquer atrito aqui dói.

**O que mudar:**

1. **Reorganizar em 3 seções verticais empilháveis** (em vez de 2 colunas):
   - Identificação (cliente, AEN, status, responsáveis)
   - Valores (natureza, sinal, datas)
   - Atividade (sub-tabs)
2. **Botão de status** vira dropdown wide com cores por estado (verde EM EXECUÇÃO, amarelo PENDING, vermelho NÃO ACEITA — espelhando o que já existe).
3. **Validação inline da máquina de status** (ver `STATUS_CASOS.pdf` página 1): script auxiliar `validar_transicao_status` que impede sair de `PENDING ENVIO PROPOSTA` sem `pdf_proposta`, `executor`, `serviço_AEN`. Hoje isso é regra manual no PDF — virar regra de sistema.
4. **+TS direto da Ficha** (Forma 4 do `ts.pdf` página 4) com FAB.

**DoD:** todos os fluxos do `STATUS_CASOS.pdf` reproduzíveis em browser, com validação de transição bloqueando estados inconsistentes.

---

### T12. Touch-first em formulários
**Prioridade:** Média · **Estimativa:** 4–6h · **Depende de:** T05

**Por quê:** inputs do sistema atual são pequenos (consistente com FM Pro desktop). Em WD/iPad, abaixo de ~40px de altura, dedo erra alvo.

**O que mudar:**

1. **Altura mínima 44px** em todo input/dropdown/checkbox.
2. **Dropdowns com busca** (Drop-down List with auto-complete) — relevante para AEN (22 opções), STATUS (12 opções), USERS.
3. **Spacing vertical 12px** entre campos (não 4px como hoje).
4. **Date pickers nativos**: marcar campos data com `Behavior → Drop-down Calendar` + `Show Touch Keyboard`.

**DoD:** lançamento de TS completo em iPhone sem que o teclado virtual cubra o campo ativo.

---

### T15. Performance: revisar ExecuteSQL e found sets em WD
**Prioridade:** Média · **Estimativa:** 4–6h · **Depende de:** T08

**Por quê:** WD multiplica custo de cálculo (todo retorno volta para o cliente como JSON). Cálculos que rodam em 50ms no FM Pro podem demorar 800ms em WD.

**O que mudar:**

1. **Indexar** os campos usados em filtros frequentes: `CASOS.status_id`, `CASOS._fkAtoresID`, `TIME_SHEET.data`, `TIME_SHEET._fkCasosID`. Verificar no Inspector → Field → Storage → Indexing.
2. **Cache de listas estáticas** (AEN, STATUS, USERS) em variáveis globais carregadas no `acesso`, em vez de relacionamentos repetidos.
3. **Limitar found sets iniciais**: na Home, default = casos ativos do mês corrente, não todos os 6018.
4. Auditar **unstored calcs** em campos visíveis em portal/list (cada um é recálculo por linha por refresh).

**DoD:** GESC e Ficha Cliente carregam em <2.5s p95 em WD (medido via Network tab do browser).

---

## Onda 5 — Validação (≈ 6–8h)

### T13. Smoke tests cross-browser + iPad
**Prioridade:** Alta · **Estimativa:** 6–8h · **Depende de:** todas

**Por quê:** WebDirect tem diferenças sutis entre Safari/Chrome/Firefox/Edge (especialmente em popovers, date pickers e fontes). Sem teste explícito, vai descobrir em produção.

**Matriz de teste:**

| Cenário | Chrome Mac | Safari Mac | Safari iPad | Chrome Android | Edge Windows |
|---|---|---|---|---|---|
| Login + acesso à Home | ✅ | ✅ | ✅ | ✅ | ✅ |
| TS Forma 1 (botão +TS) | ✅ | ✅ | ✅ | ✅ | ✅ |
| TS Forma 4 (Ficha Caso) | ✅ | ✅ | ✅ | — | ✅ |
| Cadastro Cliente Prospect | ✅ | ✅ | ✅ | ✅ | ✅ |
| Mudança de status com validação | ✅ | ✅ | ✅ | ✅ | ✅ |
| GESC filtro + export Excel | ✅ | ✅ | ✅ | ✅ | ✅ |
| Lembrete server-side recebido | ✅ | ✅ | ✅ | ✅ | ✅ |
| Logout limpa sessão | ✅ | ✅ | ✅ | ✅ | ✅ |

**Documentar bugs em** `/docs/fase1-bugs.md` enquanto testa.

---

## Ordem de execução recomendada

```
Semana 1: T01 → T04 → T05 → T02 → T16
Semana 2: T14 → T11 → T03 → T06 → T07
Semana 3: T08 → T09
Semana 4: T10 → T12 → T15 → T13
```

Em qualquer semana, reserve 20% do tempo para imprevistos (especialmente Onda 4 — layouts sempre demoram mais).

---

## Riscos conhecidos

| Risco | Mitigação |
|---|---|
| Mudanças de schema (T04) quebram scripts existentes que ainda não foram refatorados | Manter campos antigos como **aliases via auto-enter calc** apontando para TENANT_CONFIG durante a transição |
| FM Server agendado falha silenciosamente (T03) | Adicionar log em tabela `_LOG_JOBS` e alerta por email para `email_financeiro` se nenhum lembrete enviado em dia útil |
| WebDirect license cap atingido durante teste (T13) | Validar limite de sessões concorrentes no Admin Console antes de convidar betatesters |
| Theme custom (T05) tem regressões em refresh do FM | Exportar `.xml` do theme após cada milestone e commitar no git |
| Performance em 255k TS (T15) só aparece em prod | Replicar o subset com `random sampling` mantendo proporção mensal real, não os 5k mais recentes |

---

## Definição de feito da Fase 1

Um sócio do escritório consegue, **somente via browser**, em qualquer dispositivo:

1. Logar com sua conta sem ver dialog de "WebDirect"
2. Ver TO DO LIST do dia embutido na Home
3. Lançar um TS pela Forma 1 (botão +TS)
4. Abrir uma Ficha do Caso e mudar status com validação automática das pré-condições
5. Filtrar GESC por seu nome e ver casos pendentes em <3s
6. Receber por email um lembrete enviado pelo servidor (não pelo loop client-side)
7. Fazer logout e ver a sessão liberada no Admin Console

Sem nenhuma menção a "Guarnera", "GuaLAB", emails `@guarnera.com.br` ou janela flutuante.
