# Guia Completo: Banco de Dados com Supabase e Flutter

## 📋 Estrutura Criada

```
lib/
├── config/
│   └── supabase_config.dart          # Configuração do Supabase
├── models/                            # Modelos de dados existentes
├── repositories/
│   ├── repository_base.dart          # Classe base para CRUD
│   ├── usuario_repository.dart       # CRUD de Usuários
│   ├── prestador_repository.dart     # CRUD de Prestadores
│   ├── cliente_repository.dart       # CRUD de Clientes
│   ├── servico_repository.dart       # CRUD de Serviços
│   ├── avaliacao_repository.dart     # CRUD de Avaliações
│   └── verificacao_repository.dart   # CRUD de Verificações
├── examples/
│   └── exemplo_uso_repositorios.dart # Exemplos de uso
└── main.dart                         # Inicialização do Supabase

database/
└── supabase_schema.sql               # Script SQL para criar tabelas
```

## 🚀 Passo 1: Configurar Supabase

### 1.1 Criar Projeto no Supabase
1. Acesse https://supabase.com
2. Faça login ou crie uma conta
3. Clique em "New Project"
4. Preencha os detalhes e crie o projeto
5. Copie a URL e a Anon Key do seu projeto

### 1.2 Adicionar Credenciais no Projeto
Edite `lib/config/supabase_config.dart`:

```dart
class SupabaseConfig {
  static const String supabaseUrl = 'https://seu-projeto.supabase.co';
  static const String supabaseKey = 'sua-chave-publica-supabase';
  // ... resto do código
}
```

### 1.3 Executar Script SQL
No painel do Supabase:
1. Vá para "SQL Editor"
2. Clique em "New Query"
3. Copie e cole todo o conteúdo de `database/supabase_schema.sql`
4. Clique em "Run"

## 📦 Passo 2: Instalar Dependências

```bash
cd biscatesistema
flutter pub get
```

## 🔧 Passo 3: Uso Básico dos Repositórios

### Criar um Novo Usuário

```dart
import 'package:biscatesistema/models/usuario.dart';
import 'package:biscatesistema/repositories/usuario_repository.dart';

final usuarioRepo = UsuarioRepository();

// Criar usuário
final novoUsuario = Usuario(
  nomeCompleto: 'João Silva',
  telefone: '11999999999',
  email: 'joao@example.com',
  senhaHash: 'hash_da_senha',
  tipo: UserType.cliente,
  dataCadastro: DateTime.now(),
  endereco: 'Rua A, 123',
);

final usuarioCriado = await usuarioRepo.create(usuarioRepo.toJson(novoUsuario));
print('Usuário criado: ${usuarioCriado?.nomeCompleto}');
```

### Buscar Usuário por Email

```dart
final usuario = await usuarioRepo.findByEmail('joao@example.com');
if (usuario != null) {
  print('Usuário encontrado: ${usuario.nomeCompleto}');
}
```

### Listar Todos os Prestadores

```dart
final prestadores = await usuarioRepo.findByTipo(UserType.prestador);
for (var p in prestadores) {
  print('- ${p.nomeCompleto}');
}
```

### Criar um Serviço

```dart
import 'package:biscatesistema/models/servico.dart';
import 'package:biscatesistema/repositories/servico_repository.dart';

final servicoRepo = ServicoRepository();

final novoServico = Servico(
  idCliente: 1,
  categoria: 'Elétrica',
  descricaoProblema: 'Instalação de ventilador',
  dataSolicitacao: DateTime.now(),
  status: ServicoStatus.aguardandoProposta,
);

final servicoCriado = await servicoRepo.create(servicoRepo.toJson(novoServico));
```

### Buscar Serviços de um Cliente

```dart
final servicos = await servicoRepo.findByCliente(1);
for (var s in servicos) {
  print('${s.categoria}: ${s.status.name}');
}
```

### Enviar Proposta

```dart
final servicoAtualizado = await servicoRepo.updateProposta(1, 150.0);
print('Proposta: R\$ ${servicoAtualizado?.valorProposto}');
```

### Aceitar Proposta

```dart
final servicoAtualizado = await servicoRepo.aceitarProposta(
  1, // ID do serviço
  2, // ID do prestador
);
```

### Concluir Serviço com Avaliação

```dart
final servicoAtualizado = await servicoRepo.concluirComAvaliacao(
  1,                           // ID do serviço
  5,                           // Nota (1-5)
  'Excelente trabalho!',      // Comentário
);
```

## 🎯 Métodos Disponíveis em Cada Repositório

### UsuarioRepository
- `create(data)` - Criar novo usuário
- `read(column, value)` - Ler usuário
- `readAll()` - Listar todos
- `findByEmail(email)` - Buscar por email
- `findByTipo(tipo)` - Buscar por tipo
- `update(column, value, data)` - Atualizar
- `updateStatus(id, ativo)` - Ativar/Desativar
- `updateLocalizacao(id, gps)` - Atualizar localização
- `delete(column, value)` - Deletar

### PrestadorRepository
- `findByIdUsuario(id)` - Buscar por ID de usuário
- `findVerificados()` - Listar verificados
- `findByCategoria(categoria)` - Buscar por categoria
- `updateAvaliacao(id, nota, total)` - Atualizar avaliação
- `updateSelo(id, verificado)` - Atualizar selo
- `addCategoria(id, categoria)` - Adicionar categoria
- + todos os métodos base

### ServicoRepository
- `findByCliente(id)` - Serviços do cliente
- `findByPrestador(id)` - Serviços do prestador
- `findByStatus(status)` - Buscar por status
- `findByCategoria(categoria)` - Buscar por categoria
- `updateStatus(id, status)` - Atualizar status
- `updateProposta(id, valor)` - Enviar proposta
- `aceitarProposta(id, idPrestador)` - Aceitar proposta
- `concluirComAvaliacao(id, nota, comentario)` - Concluir
- + todos os métodos base

### AvaliacaoRepository
- `findByServico(id)` - Avaliações de um serviço
- `calcularMediaAvaliacoes(id)` - Calcular média
- `updateAvaliacao(id, nota, comentario)` - Atualizar
- + todos os métodos base

### VerificacaoRepository
- `findByPrestador(id)` - Verificações do prestador
- `findPendentes()` - Verificações pendentes
- `aprovar(id)` - Aprovar
- `rejeitar(id, motivo)` - Rejeitar
- + todos os métodos base

## ⚠️ Tratamento de Erros

```dart
try {
  final usuario = await usuarioRepo.findByEmail('email@example.com');
} on PostgrestException catch (e) {
  print('Erro Postgrest: ${e.message}');
} catch (e) {
  print('Erro geral: $e');
}
```

## 🔒 Segurança

1. **Nunca commite credenciais** no Git
2. Use variáveis de ambiente em produção
3. Configure Row Level Security (RLS) no Supabase
4. Valide sempre no backend
5. Use HTTPS sempre

## 📊 Exemplo Completo: Fluxo de Serviço

```dart
// 1. Cliente solicita um serviço
final servico = Servico(
  idCliente: clienteId,
  categoria: 'Elétrica',
  descricaoProblema: 'Instalar lâmpada LED',
  dataSolicitacao: DateTime.now(),
);
final servicoCriado = await servicoRepo.create(servicoRepo.toJson(servico));

// 2. Prestador envia proposta
await servicoRepo.updateProposta(servicoCriado!.idServico!, 100.0);

// 3. Cliente aceita proposta
await servicoRepo.aceitarProposta(servicoCriado.idServico!, prestadorId);

// 4. Serviço é executado
await servicoRepo.update('id_servico', servicoCriado.idServico!, {
  'data_execucao': DateTime.now().toIso8601String(),
  'status': 'concluido',
});

// 5. Cliente avalia
await servicoRepo.concluirComAvaliacao(
  servicoCriado.idServico!,
  5,
  'Ótimo trabalho!',
);

// 6. Atualizar média de avaliação do prestador
final avaliacoes = await servicoRepo.findByPrestador(prestadorId);
final media = avaliacoes
    .where((s) => s.avaliacaoCliente != null)
    .fold<double>(0, (sum, s) => sum + s.avaliacaoCliente!)
    / avaliacoes.length;
await prestadorRepo.updateAvaliacao(prestadorId, media, avaliacoes.length);
```

## 🧪 Testar a Conexão

```dart
void testarConexao() async {
  try {
    // Tenta buscar todos os usuários
    final usuarios = await usuarioRepo.readAll();
    print('✅ Conexão OK! ${usuarios.length} usuários encontrados');
  } catch (e) {
    print('❌ Erro na conexão: $e');
  }
}
```

## 📝 Notas Importantes

- As tabelas usam `id_usuario`, `id_prestador`, etc. (snake_case)
- Os modelos Dart usam `idUsuario`, `idPrestador`, etc. (camelCase)
- A conversão é feita automaticamente nos repositórios
- Row Level Security (RLS) está habilitado - configure regras de acesso
- Use `copyWith()` para criar versões modificadas de objetos

## 🆘 Troubleshooting

**Erro: "Could not find the correct Provider"**
- Veja `lib/config/supabase_config.dart` para mais detalhes sobre providers

**Erro de conexão**
- Verifique URL e chave no `supabase_config.dart`
- Verifique internet no dispositivo
- Cheque se o Supabase está online

**Erro: tabela não existe**
- Execute o script SQL em `database/supabase_schema.sql`
- Verifique se as tabelas foram criadas no Supabase

Para exemplos completos, veja `lib/examples/exemplo_uso_repositorios.dart`
