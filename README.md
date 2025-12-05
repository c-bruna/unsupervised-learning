## 📌 **Descrição do Repositório**

Este repositório foi criado para as atividades da disciplina **Aprendizado de Máquina Não-Supervisionado**.

---

# 🚀 **Pré-requisitos**

Antes de começar, instale:

* **Python 3.10+**
* **VSCode**
* Extensão do **Python** no VSCode
* Extensão **Jupyter** no VSCode

---

# 🛠️ **Configuração do Ambiente**

## 1️⃣ Criar ambiente virtual

No diretório do projeto:

```bash
python -m venv venv
```

## 2️⃣ Ativar o ambiente

### Windows:

```bash
venv\Scripts\activate
```

Você deve ver `(venv)` no começo do terminal.

---

# 🧠 **Selecionar o Kernel no VSCode**

Para rodar corretamente os notebooks:

1. Abra o arquivo `.ipynb`
2. No canto superior direito, clique em **Selecionar Kernel**
3. Escolha a opção que contém `venv` no nome, por exemplo:

   ```
   venv(Python {versão}) 
   ```

Isso garante que o notebook use o ambiente virtual com as dependências instaladas.

---

# 📦 **Instalar dependências**

Com o ambiente ativado:

```bash
pip install -r requirements.txt
```

---

# 🧹 **Atualizando dependências**

Após instalar novas bibliotecas:

```bash
pip freeze > requirements.txt
```