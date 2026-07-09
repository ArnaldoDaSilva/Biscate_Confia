# Modelagem UML - BiscateConfia

## Diagrama de Classes

```
┌─────────────────────────────────────────────┐
│            USUÁRIO (Base)                   │
├─────────────────────────────────────────────┤
│ - idUsuario: int (PK)                       │
│ - nomeCompleto: String                      │
│ - telefone: String                          │
│ - email: String (UNIQUE)                    │
│ - senhaHash: String                         │
│ - tipo: Enum[cliente, prestador, admin]     │
│ - dataCadastro: DateTime                    │
│ - estaAtivo: Boolean                        │
│ - endereco: String                          │
│ - localizacaoGPS: String                    │
├─────────────────────────────────────────────┤
│ + create()                                  │
│ + read()                                    │
│ + update()                                  │
│ + delete()                                  │
└─────────────────────────────────────────────┘
          ▲                    ▲
          │ Herança           │ Herança
          │                    │
    ┌─────┴─────────┐    ┌─────┴─────────┐
    │  PRESTADOR    │    │   CLIENTE     │
    ├───────────────┤    ├───────────────┤
    │ - idPrestador │    │ - idCliente   │
    │ - descricao   │    │ - historico   │
    │ - selo        │    │   contracoes  │
    │ - avaliacao   │    └───────────────┘
    │ - categorias  │
    └───────────────┘
          │
          │ 1:N (possui)
          │
    ┌─────▼─────────────────────────┐
    │     VERIFICAÇÃO               │
    ├───────────────────────────────┤
    │ - idVerificacao: int (PK)     │
    │ - idPrestador: int (FK)       │
    │ - tipoDocumento: String       │
    │ - numeroDocumento: String     │
    │ - dataVerificacao: DateTime   │
    │ - status: Enum               │
    │ - motivoRejeicao: String      │
    └───────────────────────────────┘

┌─────────────────────────────────────────────┐
│           SERVIÇO                           │
├─────────────────────────────────────────────┤
│ - idServico: int (PK)                       │
│ - idCliente: int (FK) → CLIENTE             │
│ - idPrestador: int (FK) → PRESTADOR         │
│ - categoria: String                         │
│ - descricaoProblema: String                 │
│ - dataSolicitacao: DateTime                 │
│ - dataExecucao: DateTime                    │
│ - valorProposto: Double                     │
│ - status: Enum[aguardandoProposta, ...]     │
│ - avaliacaoCliente: int (1-5)               │
│ - comentarioCliente: String                 │
├─────────────────────────────────────────────┤
│ + create()                                  │
│ + findByCliente()                           │
│ + findByPrestador()                         │
│ + updateStatus()                            │
│ + concluirComAvaliacao()                    │
└─────────────────────────────────────────────┘
          │
          │ 1:N (possui)
          │
    ┌─────▼─────────────────────────┐
    │       AVALIAÇÃO               │
    ├───────────────────────────────┤
    │ - idAvaliacao: int (PK)       │
    │ - idServico: int (FK)         │
    │ - nota: int (1-5)             │
    │ - comentario: String          │
    │ - data: DateTime              │
    └───────────────────────────────┘
```

## Relacionamentos

| Tabela | Relaciona com | Tipo | Descrição |
|--------|--------------|------|-----------|
| Prestador | Usuario | 1:1 | Cada prestador é um usuário |
| Cliente | Usuario | 1:1 | Cada cliente é um usuário |
| Verificacao | Prestador | 1:N | Um prestador pode ter múltiplas verificações |
| Servico | Cliente | 1:N | Um cliente pode ter múltiplos serviços |
| Servico | Prestador | 1:N | Um prestador pode ter múltiplos serviços |
| Avaliacao | Servico | 1:N | Um serviço pode ter múltiplas avaliações |

## Estados de Serviço

```
                    ┌─────────────────────┐
                    │ aguardandoProposta  │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ propostaEnviada     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ aceito              │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ concluido           │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ avaliado            │
                    └─────────────────────┘

Ou:

                    ┌─────────────────────┐
                    │ cancelado           │
                    └─────────────────────┘
```

## Tipos de Usuário

```
┌─────────────────────────┐
│     Tipos de Usuário    │
├─────────────────────────┤
│ • cliente               │  Solicita serviços
│ • prestador             │  Oferece serviços
│ • avaliador             │  Verifica prestadores
│ • admin                 │  Gerencia plataforma
└─────────────────────────┘
```

## Fluxo de Serviço (Workflow)

```
    CLIENTE                         PRESTADOR                SISTEMA
       │                               │                         │
       │  1. Solicita Serviço          │                         │
       ├──────────────────────────────>│                         │
       │     (Estado: aguardandoProposta)                        │
       │                               │                         │
       │                    2. Visualiza Solicitação             │
       │                               │                         │
       │                    3. Envia Proposta                    │
       │                    (Estado: propostaEnviada)           │
       │<──────────────────────────────┤                         │
       │                               │                         │
       │  4. Revisa e Aceita Proposta   │                         │
       ├──────────────────────────────>│                         │
       │     (Estado: aceito)          │                         │
       │                               │                         │
       │                    5. Executa Serviço                  │
       │                               │                         │
       │                    6. Marca como Concluído             │
       │<──────────────────────────────┤                         │
       │     (Estado: concluido)       │                         │
       │                               │                         │
       │  7. Avalia Prestador          │                         │
       ├──────────────────────────────>│                         │
       │     (Estado: avaliado)        │                         │
       │                               │                         │
       │                        8. Atualiza Média               │
       │                        de Avaliação do Prestador      │
       │                               │                         │
```

## Tabelas no Supabase

### usuarios
```sql
CREATE TABLE usuarios (
    id_usuario BIGSERIAL PRIMARY KEY,
    nome_completo VARCHAR(255) NOT NULL,
    telefone VARCHAR(20) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    senha_hash VARCHAR(255),
    tipo VARCHAR(50) NOT NULL,
    data_cadastro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    esta_ativo BOOLEAN DEFAULT true,
    endereco TEXT NOT NULL,
    localizacao_gps VARCHAR(255)
);
```

### prestadores
```sql
CREATE TABLE prestadores (
    id_prestador BIGSERIAL PRIMARY KEY,
    id_usuario BIGINT NOT NULL UNIQUE,
    descricao TEXT,
    selo_verificado BOOLEAN DEFAULT false,
    data_verificacao TIMESTAMP,
    avaliacao_media DECIMAL(3,2) DEFAULT 0.00,
    total_avaliacoes INTEGER DEFAULT 0,
    categorias_servico TEXT[] DEFAULT '{}',
    FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario)
);
```

### clientes
```sql
CREATE TABLE clientes (
    id_cliente BIGSERIAL PRIMARY KEY,
    id_usuario BIGINT NOT NULL UNIQUE,
    FOREIGN KEY (id_usuario) REFERENCES usuarios(id_usuario)
);
```

### servicos
```sql
CREATE TABLE servicos (
    id_servico BIGSERIAL PRIMARY KEY,
    id_cliente BIGINT,
    id_prestador BIGINT,
    categoria VARCHAR(100) NOT NULL,
    descricao_problema TEXT NOT NULL,
    data_solicitacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    data_execucao TIMESTAMP,
    valor_proposto DECIMAL(10,2),
    status VARCHAR(50) DEFAULT 'aguardandoProposta',
    avaliacao_cliente INTEGER,
    comentario_cliente TEXT,
    FOREIGN KEY (id_cliente) REFERENCES clientes(id_cliente),
    FOREIGN KEY (id_prestador) REFERENCES prestadores(id_prestador)
);
```

### avaliacoes
```sql
CREATE TABLE avaliacoes (
    id_avaliacao BIGSERIAL PRIMARY KEY,
    id_servico BIGINT NOT NULL,
    nota INTEGER NOT NULL,
    comentario TEXT NOT NULL,
    data TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (id_servico) REFERENCES servicos(id_servico)
);
```

### verificacoes
```sql
CREATE TABLE verificacoes (
    id_verificacao BIGSERIAL PRIMARY KEY,
    id_prestador BIGINT NOT NULL,
    tipo_documento VARCHAR(50) NOT NULL,
    numero_documento VARCHAR(50) NOT NULL,
    data_verificacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(50) DEFAULT 'pendente',
    motivo_rejeicao TEXT,
    FOREIGN KEY (id_prestador) REFERENCES prestadores(id_prestador)
);
```
