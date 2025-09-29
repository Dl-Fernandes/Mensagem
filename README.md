# 🕑 Mensagem por Horário

Este projeto foi desenvolvidoncomo exercício do curso **Entendendo métos Java** da [DIO](https://www.dio.me/). O objetivo é praticar o uso de **métodos** exibindo mensagens diferentes conforme o horário atual do sistema.

---
## 📌Funcionalidade
- Exibe a **data** e **hora atual** formatadas.
- Mostra mensagem personalizada de acordo com o horário:
    
    -> **Bom dia** (entre 5h e 11h59).
    
    -> **Boa tarde** (entre 12h e 17h59).

    -> **Boa noite** (entre 18h e 4h59).

    ---
## 📂 Estrutura do projeto

📦 projeto-mensagem

    -> App.java // Classe prncipal: exibe data, hora e chama o método mensagem().
    -> Hora.java // Classe auxiliar com método mensagem().
    -> README.md // Documentação do projeto