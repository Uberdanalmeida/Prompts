# **Projeto Prompts Manager** 

![profile](./imagem/projeto-prompts.png)

# 💬 Prompt Manager

Um app simples, bonito e funcional para salvar, buscar e gerenciar seus prompts favoritos!  
Feito com **HTML, CSS e JavaScript puro**.

---

## ✨ Funcionalidades

✅ **Criar prompts** – escreva um título e um conteúdo e salve no armazenamento local.  
🔍 **Buscar** – filtre seus prompts pelo título rapidamente.  
✏️ **Editar** – abra um prompt, edite e salve novamente.  
🗑️ **Excluir** – remova os que não precisa mais.  
📋 **Copiar conteúdo** – copie o texto do prompt direto pra área de transferência.  
💾 **Salvamento automático (LocalStorage)** – nada se perde, tudo fica salvo no navegador.  
📱 **Responsivo** – funciona em telas grandes e pequenas, com menu lateral retrátil.  

---

## 🧠 Como funciona

O app usa o `localStorage` do navegador para guardar os prompts.  
Cada prompt é um objeto com:

```js
{
  id: "id_único",
  title: "Título do prompt",
  content: "<p>Conteúdo do prompt</p>"
}
