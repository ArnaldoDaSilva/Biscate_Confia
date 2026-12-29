# BiscateConfia - Sistema de Serviços

Sistema completo de contratação de serviços com Flutter e Supabase.

## 🚀 Funcionalidades

- ✅ Autenticação completa (registro/login) com Supabase
- ✅ Gerenciamento de usuários (Clientes e Prestadores)
- ✅ Sistema de serviços com propostas e avaliações
- ✅ Verificação de prestadores
- ✅ Sistema de avaliações e reputação
- ✅ CRUD completo para todas as entidades

## 📋 Pré-requisitos

- Flutter SDK (versão 3.0 ou superior)
- Conta no [Supabase](https://supabase.com)
- Projeto Supabase configurado

## 🛠️ Configuração

### 1. Configurar Supabase

1. Crie um novo projeto no Supabase
2. Vá para Settings > API
3. Copie a URL do projeto e a chave anônima (anon key)

### 2. Configurar o projeto Flutter

1. Clone o repositório
2. Instale as dependências:
   ```bash
   flutter pub get
   ```

3. Configure as credenciais do Supabase em `lib/config/supabase_config.dart`:
   ```dart
   class SupabaseConfig {
     static const String supabaseUrl = 'SUA_URL_DO_SUPABASE';
     static const String supabaseAnonKey = 'SUA_ANON_KEY_DO_SUPABASE';
   }
   ```

### 3. Executar o schema do banco

1. No painel do Supabase, vá para SQL Editor
2. Execute o script `database/supabase_schema.sql`
3. Verifique se todas as tabelas foram criadas corretamente

## 🏗️ Arquitetura

### Models (Dart)
- `Usuario` - Usuários do sistema (clientes/prestadores/admin)
- `Prestador` - Informações específicas dos prestadores
- `Servico` - Solicitações de serviço
- `Avaliacao` - Avaliações dos serviços
- `Verificacao` - Processo de verificação dos prestadores

### Repositories (Padrão Repository)
- `UsuarioRepository` - CRUD de usuários
- `PrestadorRepository` - CRUD de prestadores
- `ServicoRepository` - CRUD de serviços
- `AvaliacaoRepository` - CRUD de avaliações
- `VerificacaoRepository` - CRUD de verificações

### Services
- `AuthService` - Autenticação e registro
- `UsuarioService` - Lógica de negócio de usuários

### Providers (State Management)
- `AuthProvider` - Gerenciamento de estado de autenticação

## 🔐 Autenticação

O sistema usa autenticação baseada em email/senha com hash SHA-256 para segurança.

### Registro de usuário:
```dart
final response = await authService.register(
  nome: 'João Silva',
  email: 'joao@example.com',
  telefone: '11999999999',
  endereco: 'Rua A, 123',
  password: 'senha123',
  userType: UserType.cliente,
);
```

### Login:
```dart
final response = await authService.login(
  email: 'joao@example.com',
  password: 'senha123',
);
```

## 📊 Estrutura do Banco de Dados

### Tabelas Principais

#### usuarios
```sql
- id_usuario (SERIAL PRIMARY KEY)
- nome_completo (VARCHAR)
- telefone (VARCHAR)
- email (VARCHAR UNIQUE)
- senha_hash (VARCHAR)
- tipo (VARCHAR) -- 'cliente', 'prestador', 'admin'
- data_cadastro (TIMESTAMP)
- endereco (TEXT)
- localizacao_gps (VARCHAR)
- esta_ativo (BOOLEAN DEFAULT TRUE)
```

#### prestadores
```sql
- id_prestador (SERIAL PRIMARY KEY)
- id_usuario (INTEGER REFERENCES usuarios)
- descricao (TEXT)
- categorias_servico (TEXT[])
- selo_verificado (BOOLEAN DEFAULT FALSE)
- avaliacao_media (DECIMAL DEFAULT 0)
- total_avaliacoes (INTEGER DEFAULT 0)
```

#### servicos
```sql
- id_servico (SERIAL PRIMARY KEY)
- id_cliente (INTEGER REFERENCES usuarios)
- id_prestador (INTEGER REFERENCES usuarios NULL)
- categoria (VARCHAR)
- descricao_problema (TEXT)
- data_solicitacao (TIMESTAMP)
- status (VARCHAR)
- valor_proposto (DECIMAL NULL)
- data_proposta (TIMESTAMP NULL)
- avaliacao_cliente (INTEGER NULL)
- comentario_cliente (TEXT NULL)
- data_conclusao (TIMESTAMP NULL)
```

#### avaliacoes
```sql
- id_avaliacao (SERIAL PRIMARY KEY)
- id_servico (INTEGER REFERENCES servicos)
- id_avaliador (INTEGER REFERENCES usuarios)
- id_avaliado (INTEGER REFERENCES usuarios)
- nota (INTEGER) -- 1-5
- comentario (TEXT)
- data_avaliacao (TIMESTAMP)
```

#### verificacoes
```sql
- id_verificacao (SERIAL PRIMARY KEY)
- id_prestador (INTEGER REFERENCES usuarios)
- tipo_documento (VARCHAR)
- numero_documento (VARCHAR)
- status (VARCHAR) -- 'pendente', 'aprovada', 'rejeitada'
- data_solicitacao (TIMESTAMP)
- data_analise (TIMESTAMP NULL)
- observacoes (TEXT NULL)
```

## 🧪 Testes

### Executar testes unitários:
```bash
flutter test
```

### Teste de integração completo:
```dart
final exemplo = ExemploUsoRepositorios();
await exemplo.executarTesteCompleto();
```

## 📱 Telas Implementadas

- `LoginScreen` - Tela de login
- `RegisterScreen` - Tela de registro
- `HomeScreen` - Tela inicial
- `ProfileScreen` - Perfil do usuário
- `ServiceScreen` - Solicitação de serviços
- `ProviderScreen` - Lista de prestadores

## 🔧 Desenvolvimento

### Adicionar novo repositório:
1. Criar classe que herda de `RepositoryBase<T>`
2. Implementar métodos específicos se necessário
3. Adicionar ao `AuthService` ou criar novo service

### Adicionar nova tela:
1. Criar arquivo em `lib/screen/`
2. Usar `Provider.of<AuthProvider>` para acesso ao estado
3. Seguir o padrão de design das outras telas

## 🚀 Deploy

### Build para produção:
```bash
flutter build apk --release
flutter build ios --release
```

### Configurações de produção:
- Atualizar URLs do Supabase para produção
- Configurar variáveis de ambiente
- Habilitar RLS (Row Level Security) no Supabase

## 📝 Licença

Este projeto está sob a licença MIT.

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📞 Suporte

Para dúvidas ou problemas:
- Abra uma issue no GitHub
- Entre em contato: as3904844@example.com
