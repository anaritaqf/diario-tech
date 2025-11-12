# 🚀 Guia Rápido: Criar e Publicar um Repositório no GitHub

| 🧭 Etapa | 🧩 Ação / Comando | 📝 Descrição | 💡 Resultado Esperado |
|-----------|------------------|--------------|------------------------|
| **1** | `git --version` | Verifica se o Git está instalado | Mostra a versão do Git instalada |
| **2** | `mkdir meu-projeto` <br> `cd meu-projeto` | Cria e acessa a pasta do projeto | Pasta local pronta para iniciar o Git |
| **3** | `git init` | Inicia o repositório Git local | Cria a pasta `.git` e começa o controle de versão |
| **4** | `echo "# Meu Projeto" > README.md` | Cria um arquivo README inicial | Adiciona um título ao projeto |
| **5** | `git add .` | Adiciona arquivos para o próximo commit | Todos os arquivos prontos para commit |
| **6** | `git commit -m "Primeiro commit"` | Cria o primeiro commit local | Versão inicial salva |
| **7** | Criar repositório no [GitHub](https://github.com/new) | Crie um repositório **sem README** | Repositório remoto criado |
| **8** | `git remote add origin https://github.com/seu-usuario/meu-projeto.git` | Conecta o repositório local ao remoto | Define o destino “origin” no GitHub |
| **9** | `git branch -M main` | Define o nome da branch principal | Branch principal renomeada para `main` |
| **10** | `git push -u origin main` | Envia o repositório local para o GitHub | Projeto publicado no GitHub 🎉 |
| **11 (futuro)** | `git add .` <br> `git commit -m "Atualiza projeto"` <br> `git push` | Atualiza o repositório com novas mudanças | Sincroniza código local com GitHub |

---

## ⚙️ Dica Extra
- Você pode usar **VS Code** para fazer *commit* e *push* sem terminal.  
- No canto inferior esquerdo, clique no nome da branch → escolha **Push** ou **Publish Branch**.  
- Ative o login GitHub em:  
  **Settings → Accounts → Sign in with GitHub**

---

📘 **Resumo visual do fluxo:**
[Código local] → git add → git commit → git push → [GitHub remoto]