<div align="center"> <a href="https://github.com/YuriSidneyForjaz"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3200&pause=1400&color=3FB950&center=true&vCenter=true&width=940&height=50&lines=FORSYD+Systems+%E2%80%94+Engenharia+de+Software+Determin%C3%ADstica;Motores+Local-First+%E2%80%A2+Sistemas+de+Baixo+N%C3%ADvel+%E2%80%A2+Automa%C3%A7%C3%A3o+CLI;Especifica%C3%A7%C3%A3o+Formal+%E2%86%92+C%C3%B3digo+Audit%C3%A1vel+%E2%86%92+Zero+Depend%C3%AAncias+Ocultas" alt="FORSYD Systems" /> </a> </div>

<div align="center"> <img src="https://img.shields.io/badge/Arquitetura-Local--First%20%26%20Determin%C3%ADstica-238636?style=flat-square&labelColor=161B22" alt="Arquitetura Local-First" /> <img src="https://img.shields.io/badge/N%C3%BAcleo-C%20%C2%B7%20Rust%20%C2%B7%20Python%20%C2%B7%20SQLite-30363D?style=flat-square&labelColor=161B22" alt="Núcleo Tecnológico" /> <img src="https://img.shields.io/badge/Linhagem-FORSYD--Academy%20(T0--T25)-30363D?style=flat-square&labelColor=161B22" alt="Linhagem Curricular" /> <img src="https://img.shields.io/badge/Versionamento-SemVer%202.0.0-30363D?style=flat-square&labelColor=161B22" alt="SemVer" /> <a href="https://github.com/YuriSidneyForjaz"> <img src="https://img.shields.io/badge/Mantenedor-Yuri%20Sidney%20Forjaz-3FB950?style=flat-square&labelColor=161B22&logo=github&logoColor=white" alt="Mantenedor" /> </a> </div>

<br>

# FORSYD Systems

Organização dedicada ao projeto e implementação de software de engenharia, motores de armazenamento *local-first*, protocolos binários, ferramentas de auditoria e infraestrutura construídos para operação determinística e longevidade de código. Idealizada e mantida por [Yuri Sidney Forjaz](https://github.com/YuriSidneyForjaz).

> \[!NOTE\] **Fronteira Arquitetural no Ecossistema:** Enquanto a [FORSYD Academy](https://github.com/FORSYD-Academy) concentra o currículo formal e as implementações didáticas dos primeiros princípios (`T0`–`T25`) e a [FORSYD Labs](https://github.com/FORSYD-Labs) reúne computação científica e sistemas ciberfísicos, a **FORSYD Systems** foca em bibliotecas reutilizáveis de sistema, persistência em disco e ferramentas de infraestrutura. Cada repositório é publicado apenas após atingir estabilidade de especificação e cobertura determinística de testes.

---

## Posição no Ecossistema FORSYD

```text
                       [ FORSYD-Academy ]
             Fundamentos, Provas e Currículo (T0–T25)
                        /              \
                       v                v
          [ FORSYD-Systems ]        [ FORSYD-Labs ]
   Software Local-First, Dados,   Simulação Física, DSP/SDR,
   Protocolos Binários e CLI      Bare-Metal, Controle e PO

                               │
                               ▼
                       [ FORSYD-Field ]
         Estudos Dirigidos • Drills • Protótipos Pessoais
```

---

## Contratos de Engenharia de Software

Todo sistema, biblioteca ou utilitário hospedado nesta organização é construído sob cinco restrições técnicas obrigatórias:

1. **Soberania de Dados e Operação Local-First:** Os dados residem no disco local do usuário em formatos abertos, documentados e inspecionáveis (`SQLite` em modo WAL, estruturas binárias especificadas ou texto plano UTF-8), operando integralmente offline sem dependência de serviços proprietários em nuvem.
2. **Orçamento Explícito de Recursos e Determinismo:** Controle rigoroso sobre posse de memória (alocadores estáticos, arenas e buffers limitados), ausência de *side effects* ocultos, propagação explícita de erros e previsibilidade de latência e consumo de I/O.
3. **Integridade Verificável em Disco e Rede:** Operações críticas de persistência ou transporte utilizam transações atômicas, *Write-Ahead Logging* (WAL) e verificação determinística via *checksums* (`CRC-32` / `SHA-256`) contra corrupção parcial ou queda abrupta de energia.
4. **Engenharia de Produção Aplicada ao Ciclo de Vida:** Eliminação de complexidade acidental, baixo acoplamento externo, versionamento semântico estrito (`SemVer 2.0.0`), registro obrigatório de mudanças (`CHANGELOG.md`) e suíte reproduzível de testes antes de qualquer release.
5. **Rastreabilidade Teórica (`Academy → Systems`):** Todo componente de produção documenta explicitamente a linhagem matemática e computacional dos cursos da [FORSYD Academy](https://github.com/FORSYD-Academy) que fundamentam sua arquitetura.

---

## Anatomia Padrão dos Repositórios

Para garantir consistência entre bibliotecas de baixo nível em C/Rust e ferramentas operacionais em Python, todo repositório publicado nesta organização adota a mesma estrutura base:

```text
<nome-do-repositorio>/
 ├── SPEC.md             # Contrato técnico, formato binário/esquema e invariantes
 ├── CHANGELOG.md        # Histórico versionado de alterações (SemVer 2.0.0)
 ├── LICENSE             # Licença explícita de uso e distribuição
 ├── src/                # Código-fonte modular com zero dependências ocultas
 ├── tests/              # Suíte determinística de testes unitários, borda e falha
 ├── benchmarks/         # Medições reproduzíveis de latência, throughput e memória
 └── docs/               # Diagramas arquiteturais e guias de integração
```

---

## Roteiro Técnico por Camada Arquitetural

Os projetos abaixo constituem o mapa plurianual da organização, organizados em quatro camadas técnicas e alimentados de forma incremental:

### Camada 1 — Núcleo de Memória e Primitivas de Sistema (`C` / `Rust`)

| Repositório | Linhagem | Escopo Técnico e Entregável | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `static-arena-allocators` | `T0-MEM-01` | Biblioteca portátil de alocadores determinísticos (`Arena`, `Pool`, `Bump` e `Ring Buffer`) para operação sem alocação dinâmica | `C99/C11` | `Na fila` |
| `deterministic-error-trace` | `T1-CLC-01` · `T1-RST-01` | Biblioteca leve de propagação determinística de erros e diagnóstico contextual sem overhead de exceções | `C99` · `Rust (#![no_std])` | `Planejado` |
| `fixed-point-numeric-core` | `T0-NUM-01` · `T9` | Aritmética de ponto fixo saturada e primitivas vetoriais determinísticas para ambientes sem FPU ou com restrição numérica | `C99` · `Rust` | `Planejado` |

### Camada 2 — Motores de Dados Local-First e Persistência (`Python` / `C` / `Rust` / `SQLite`)

| Repositório | Linhagem | Escopo Técnico e Entregável | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `local-assessment-core` | `T4` | Motor *offline-first* para gestão de bancos de questões técnicas, renderização matemática e telemetria analítica de desempenho | `Python` · `SQLite` · `KaTeX` | `Em uso local` |
| `wal-crc-storage-lib` | `T0-INT-01` · `T4` | Camada de escrita atômica em disco com *Write-Ahead Logging* (WAL), recuperação pós-falha e verificação `CRC-32` | `C99` · `Rust` | `Especificado` |
| `btree-embedded-kv` | `T0-REC-01` · `T4` | Armazenamento chave-valor embarcado baseado em páginas fixas, *B+Tree* em disco e isolamento transacional ACID | `C` · `Rust` | `Planejado` |
| `append-only-event-log` | `T4` · `T5` | Log imutável segmentado em disco para auditoria, telemetria e reconstrução determinística (*replay*) de estado | `Rust` | `Planejado` |

### Camada 3 — Automação, Auditoria e Ferramentas CLI (`Python` / `Rust`)

| Repositório | Linhagem | Escopo Técnico e Entregável | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `curriculum-asset-pipeline` | `T0-ALG-01` | Automação determinística em lote para classificação, normalização de nomes e indexação estruturada de acervos documentais | `Python (stdlib)` · `SQLite` | `Em uso local` |
| `repo-integrity-auditor` | `T0-GRF-01` · `T2-CMP-01` | Utilitário CLI para validação de estrutura de diretórios, grafos acíclicos de dependência, links internos e cabeçalhos YAML | `Python` · `Rust` | `Na fila` |
| `deterministic-backup-cli` | `T0-INT-01` · `T7` | Ferramenta incremental de espelhamento local com verificação por hash criptográfico (`SHA-256`) e manifesto auditável | `Rust` | `Planejado` |

### Camada 4 — Infraestrutura, Protocolos Binários e Sistemas Distribuídos (`C` / `Rust` / `Linux`)

| Repositório | Linhagem | Escopo Técnico e Entregável | Stack Base | Status |
| :--- | :--- | :--- | :--- | :--- |
| `zero-copy-binary-rpc` | `T5` | Protocolo compacto de enquadramento e serialização binária *zero-copy* sobre sockets TCP/Unix com detecção de corrupção | `Rust` · `C` | `Planejado` |
| `linux-sandbox-runner` | `T3-SOP-01` · `T6` | Executor isolado de processos utilizando *namespaces*, *cgroups v2* e sistemas de arquivos em camadas no kernel Linux | `C` · `Linux` | `Planejado` |
| `raft-consensus-engine` | `T5` · `T8` | Núcleo determinístico de replicação de estado e consenso distribuído tolerante a partições de rede | `Rust` | `Planejado` |

---

## Ciclo de Maturidade dos Repositórios

Cada repositório evolui por estágios explícitos de validação antes de receber exposição pública:

```text
[Planejado] ──► [Especificado] ──► [Em uso local] ──► [Publicado (v1.0+)] ──► [Manutenção LTS]
```

| Estágio | Critério Técnico de Transição |
| :--- | :--- |
| **`Planejado`** | Domínio e objetivo registrados no roteiro técnico de longo prazo. |
| **`Especificado`** | `SPEC.md` redigido com contratos de entrada/saída, formatos de dados e modos de falha mapeados. |
| **`Em uso local`** | Ferramenta funcional operando em ambiente real no disco local, em fase de refatoração e isolamento de dependências. |
| **`Publicado (v1.0+)`** | Repositório público com documentação completa, exemplos reproduzíveis, `CHANGELOG.md` e suíte de testes determinística. |
| **`Manutenção LTS`** | Artefato estável em produção, recebendo apenas correções críticas de integridade e compatibilidade. |

---

## Navegação no Ecossistema

* **Currículo Técnico e Primeiros Princípios (`T0`–`T25`):** [github.com/FORSYD-Academy](https://github.com/FORSYD-Academy)
* **Computação Científica e Sistemas Ciberfísicos:** [github.com/FORSYD-Labs](https://github.com/FORSYD-Labs)
* **Prática, Estudos Dirigidos e Protótipos Pessoais:** [github.com/FORSYD-Field](https://github.com/FORSYD-Field)
* **Perfil Mestre e Formação Acadêmica:** [github.com/YuriSidneyForjaz](https://github.com/YuriSidneyForjaz)
