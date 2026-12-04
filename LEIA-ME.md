# 🎅 Amigo Secreto da Família (versão simples)

Uma única página (`index.html`) que fala direto com o Supabase. Dá para hospedar de graça no GitHub Pages. Não precisa de servidor.

## Passo a passo

### 1. Criar as tabelas
No Supabase: **SQL Editor > New query**, cole o conteúdo de `supabase.sql` e clique em **Run**.
Isso cria as tabelas e ativa a segurança (RLS): só o usuário logado (você) consegue ler e escrever.

### 2. Criar o usuário organizador
- **Authentication > Users > Add user > Create new user**: informe seu e-mail e uma senha forte. Marque *Auto Confirm User*.
- **Authentication > Sign In / Providers** (ou *Settings*): desative **Allow new users to sign up**, para ninguém mais criar conta.

### 3. Colar as chaves no index.html
No Supabase: **Project Settings > API**. Copie a **Project URL** e a chave **anon public** e cole no começo do script do `index.html`:

```js
const SUPABASE_URL = 'https://xxxx.supabase.co';
const SUPABASE_ANON_KEY = 'eyJ...';
```

A chave `anon` é pública por natureza. Nunca use a chave `service_role` no site.

### 4. Publicar no GitHub Pages
1. Crie um repositório no GitHub e envie o `index.html` (o `supabase.sql` e este arquivo podem ir junto).
2. No repositório: **Settings > Pages > Deploy from a branch > main / (root)**.
3. Em alguns minutos o site abre em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

Para testar antes, basta abrir o `index.html` com duplo clique no computador.

## Como usar
1. Entre com o e-mail e a senha do organizador.
2. Preencha os dados da confraternização.
3. Cadastre os participantes. **Crianças sem telefone:** deixe o WhatsApp em branco e escolha a mãe em "Enviar para". Cadastre a mãe antes, ou ajuste depois na lista.
4. Adicione as restrições (casais, mães e filhos) para ninguém se tirar.
5. Clique em *Realizar sorteio* e envie a cada pessoa o resultado pelo botão de WhatsApp. Para as crianças, a mensagem vai ao telefone da mãe e diz de quem é.

Mudar participantes ou restrições depois do sorteio apaga o sorteio, e é preciso sortear de novo.

## Observação
Projetos gratuitos do Supabase são pausados após cerca de 7 dias sem uso. Se acontecer, reative pelo painel; os dados não se perdem.
