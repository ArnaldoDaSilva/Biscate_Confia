# ✅ Checklist de Configuração - BiscateConfia + Supabase

## 🎯 Antes de Começar

- [ ] Você tem uma conta no Supabase (https://supabase.com)
- [ ] Você tem Flutter instalado (`flutter --version`)
- [ ] Você tem Git configurado

---

## 📦 Passo 1: Configurar Supabase

### 1.1 Criar Projeto
- [ ] Faça login em https://supabase.com
- [ ] Clique em "New Project"
- [ ] Preencha: Nome, Senha do banco, Região
- [ ] Anote a **URL** do projeto
- [ ] Anote a **Chave Pública (Anon Key)**

### 1.2 Copiar Credenciais
- [ ] Abra `lib/config/supabase_config.dart`
- [ ] Cole a URL em `supabaseUrl`
- [ ] Cole a chave em `supabaseKey`
- [ ] Salve o arquivo

### 1.3 Executar Script SQL
- [ ] Vá ao painel Supabase
- [ ] Clique em "SQL Editor"
- [ ] Clique em "New Query"
- [ ] Abra `database/supabase_schema.sql`
- [ ] Copie TODO o conteúdo
- [ ] Cole na query do Supabase
- [ ] Clique em "Run"
- [ ] Verifique se todas as tabelas foram criadas (veja na aba "Tables")

### 1.4 Tabelas Criadas (Verificação)
- [ ] `usuarios`
- [ ] `prestadores`
- [ ] `clientes`
- [ ] `servicos`
- [ ] `avaliacoes`
- [ ] `verificacoes`

---

## 🔧 Passo 2: Configurar Flutter

### 2.1 Instalar Dependências
```bash
cd biscatesistema
flutter clean
flutter pub get
```
- [ ] Comando executado sem erros

### 2.2 Verificar pubspec.yaml
- [ ] `supabase_flutter: ^2.12.4` está presente
- [ ] `provider: ^6.1.5+1` está presente

### 2.3 Atualizar main.dart
- [ ] `lib/main.dart` está com inicialização do Supabase
- [ ] Sem erro ao executar `flutter run`

---

## 🚀 Passo 3: Testar Conexão

### 3.1 Criar Script de Teste
Crie um arquivo `lib/test_connection.dart`:

```dart
import 'package:biscatesistema/config/supabase_config.dart';
import 'package:biscatesistema/repositories/usuario_repository.dart';

void testarConexao() async {
  try {
    final usuarioRepo = UsuarioRepository();
    final usuarios = await usuarioRepo.readAll();
    print('✅ Conexão OK! ${usuarios.length} usuários encontrados');
  } catch (e) {
    print('❌ Erro: $e');
  }
}
```

### 3.2 Executar Teste
- [ ] Copie o código acima em um arquivo
- [ ] Execute: `flutter run`
- [ ] Verifique o console por "✅ Conexão OK!"

---

## 💾 Passo 4: Estrutura de Pastas

Verifique se todos os arquivos foram criados:

```
lib/
├── config/
│   ├── supabase_config.dart          ✅
│   └── (outros arquivos)
├── repositories/
│   ├── repository_base.dart          ✅
│   ├── usuario_repository.dart       ✅
│   ├── prestador_repository.dart     ✅
│   ├── cliente_repository.dart       ✅
│   ├── servico_repository.dart       ✅
│   ├── avaliacao_repository.dart     ✅
│   └── verificacao_repository.dart   ✅
├── examples/
│   └── exemplo_uso_repositorios.dart ✅
└── models/
    ├── usuario.dart                  (existente)
    ├── prestador.dart                (existente)
    ├── cliente.dart                  (existente)
    ├── servico.dart                  (existente)
    ├── avaliacao.dart                (existente)
    └── verificacao.dart              (existente)

database/
└── supabase_schema.sql               ✅

documentação/
├── BANCO_DE_DADOS_GUIA.md            ✅
├── MODELAGEM_UML.md                  ✅
└── CHECKLIST.md                      ✅
```

- [ ] Todos os arquivos acima existem

---

## 📝 Passo 5: Implementar CRUD em Sua Tela

### Exemplo: Tela de Login com Banco de Dados

```dart
import 'package:flutter/material.dart';
import 'package:biscatesistema/repositories/usuario_repository.dart';
import 'package:biscatesistema/models/usuario.dart';

class LoginScreen extends StatefulWidget {
  @override
  _LoginScreenState createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final usuarioRepo = UsuarioRepository();
  final emailController = TextEditingController();
  final senhaController = TextEditingController();

  Future<void> fazerLogin() async {
    try {
      // Buscar usuário por email
      final usuario = await usuarioRepo.findByEmail(emailController.text);
      
      if (usuario != null) {
        // Em produção, compare a senha com hash
        print('Login bem-sucedido: ${usuario.nomeCompleto}');
        // Navegue para a próxima tela
      } else {
        print('Usuário não encontrado');
      }
    } catch (e) {
      print('Erro: $e');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          TextField(
            controller: emailController,
            decoration: InputDecoration(labelText: 'Email'),
          ),
          TextField(
            controller: senhaController,
            decoration: InputDecoration(labelText: 'Senha'),
            obscureText: true,
          ),
          ElevatedButton(
            onPressed: fazerLogin,
            child: Text('Login'),
          ),
        ],
      ),
    );
  }
}
```

- [ ] Implementado em sua tela

---

## 🔐 Passo 6: Segurança

### 6.1 Row Level Security (RLS)
- [ ] Verifique se RLS está ativado em cada tabela no Supabase
- [ ] Configure políticas de acesso conforme necessário

### 6.2 Variáveis de Ambiente
- [ ] Em produção, use `flutter_dotenv` para armazenar credenciais
- [ ] Nunca commite URLs e chaves no Git

### 6.3 .gitignore
- [ ] Adicione `supabase_config.dart` ao `.gitignore` (ou apenas as credenciais)

```
# Exemplo
lib/config/supabase_config.dart
.env
.env.local
```

---

## 🆘 Passo 7: Troubleshooting

### Erro: "Could not connect to database"
- [ ] Verifique URL e chave em `supabase_config.dart`
- [ ] Verifique conexão com internet
- [ ] Verifique se o Supabase está online

### Erro: "Table does not exist"
- [ ] Execute o script SQL novamente em `database/supabase_schema.sql`
- [ ] Verifique se as tabelas aparecem em "Tables" no Supabase

### Erro: "Row Level Security violated"
- [ ] Configure as políticas RLS no Supabase
- [ ] Ou desative RLS durante desenvolvimento (não recomendado)

### Erro de Autenticação
- [ ] Verifique se o token está sendo armazenado corretamente
- [ ] Verifique se está enviando o header `Authorization: Bearer <token>`

---

## 📚 Passo 8: Próximos Passos

### Implementar nos Providers
- [ ] Integre `UsuarioRepository` com `AuthProvider`
- [ ] Integre `ServicoRepository` com `ServicoProvider`
- [ ] Integre `PrestadorRepository` com novo provider

### Exemplo:
```dart
class AuthProvider extends ChangeNotifier {
  final UsuarioRepository usuarioRepo = UsuarioRepository();
  
  Future<void> login(String email, String senha) async {
    final usuario = await usuarioRepo.findByEmail(email);
    if (usuario != null) {
      // Validate password
      notifyListeners();
    }
  }
}
```

- [ ] Criados providers personalizados

### Adicionar Validações
- [ ] Validar email antes de buscar
- [ ] Validar comprimento de senha
- [ ] Adicionar rate limiting

### Adicionar Cache Local
- [ ] Use `shared_preferences` para cache local
- [ ] Combine com Supabase para offline-first

---

## ✨ Passo 9: Validação Final

Execute os testes:

```bash
# Limpe tudo
flutter clean

# Instale novamente
flutter pub get

# Execute
flutter run
```

### Checklist Final
- [ ] Sem erros de compilação
- [ ] Sem avisos de imports não utilizados
- [ ] Conexão com Supabase funcionando
- [ ] CRUD básico operacional (create, read, update, delete)
- [ ] Telas carregando dados do banco
- [ ] Navegação entre telas sem erros

---

## 📞 Suporte

### Documentação
- [ ] Leia `BANCO_DE_DADOS_GUIA.md` para exemplos detalhados
- [ ] Leia `MODELAGEM_UML.md` para entender a estrutura
- [ ] Veja `lib/examples/exemplo_uso_repositorios.dart` para exemplos

### Links Úteis
- Supabase Docs: https://supabase.com/docs
- Flutter Docs: https://flutter.dev/docs
- Repositórios Pattern: https://pt.wikipedia.org/wiki/Repository_patern

---

## 🎉 Parabéns!

Se você marcou todos os checkboxes, sua aplicação Flutter está pronta para usar o Supabase como banco de dados! 🚀

**Próximos passos:**
1. Implemente as telas e adicione mais funcionalidades
2. Configure autenticação segura
3. Faça deploy no App Store / Play Store
