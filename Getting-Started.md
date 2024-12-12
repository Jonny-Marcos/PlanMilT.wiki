# Getting Started with PlanMilT 🚀

## English Version 🇬🇧

Welcome to PlanMilT! This guide will help you set up the application, whether you're a beginner or an advanced user.

---

### For Beginners 🧑‍💻 (Windows)

1. **Install XAMPP:**
   - Download XAMPP from [Apache Friends](https://www.apachefriends.org/index.html).
   - Follow the installation instructions.
   - Ensure that **Apache** is running in the XAMPP Control Panel.

2. **Download PlanMilT:**
   - Clone the repository or download it as a ZIP file from GitHub.
   - Extract the files into the `htdocs` folder inside the XAMPP installation directory.

3. **Prepare the Database:**
   - Ensure the `bd.db` file is located in the `database` directory of the project.
   - No additional configuration is needed for SQLite.

4. **Run the Application:**
   - Open a browser and navigate to `http://localhost/PlanMilT`.
   - Start exploring!

---

### For Advanced Users 🧑‍🔧 (Linux)

1. **Install Apache and PHP:**
   - Use your package manager (e.g., `apt`, `yum`) to install:
     ```bash
     sudo apt update
     sudo apt install apache2 php libapache2-mod-php sqlite3
     ```
   - Enable the Apache service:
     ```bash
     sudo systemctl start apache2
     sudo systemctl enable apache2
     ```

2. **Configure the Project:**
   - Clone the repository:
     ```bash
     git clone https://github.com/your-repo/PlanMilT.git
     ```
   - Move the files to the web server directory:
     ```bash
     sudo mv PlanMilT /var/www/html/
     ```
   - Set the proper permissions:
     ```bash
     sudo chown -R www-data:www-data /var/www/html/PlanMilT
     sudo chmod -R 755 /var/www/html/PlanMilT
     ```

3. **Check SQLite3:**
   - Ensure the `bd.db` file is in the correct directory.
   - Verify read and write permissions for `www-data`.

4. **Access the Application:**
   - Open a browser and go to `http://localhost/PlanMilT`.

---

### Troubleshooting 🔧
- If you encounter issues with PHP or SQLite, ensure all required PHP extensions (e.g., `pdo_sqlite`) are enabled.
- Check the browser console for any JavaScript errors.

---

## Versão em Português 🇧🇷

Bem-vindo ao PlanMilT! Este guia ajudará você a configurar a aplicação, seja você iniciante ou avançado.

---

### Para Iniciantes 🧑‍💻 (Windows)

1. **Instale o XAMPP:**
   - Baixe o XAMPP de [Apache Friends](https://www.apachefriends.org/index.html).
   - Siga as instruções de instalação.
   - Certifique-se de que **Apache** está em execução no Painel de Controle do XAMPP.

2. **Baixe o PlanMilT:**
   - Clone o repositório ou faça o download como um arquivo ZIP no GitHub.
   - Extraia os arquivos na pasta `htdocs` dentro do diretório de instalação do XAMPP.

3. **Prepare o Banco de Dados:**
   - Certifique-se de que o arquivo `bd.db` está localizado no diretório `database` do projeto.
   - Nenhuma configuração adicional é necessária para o SQLite.

4. **Execute a Aplicação:**
   - Abra um navegador e vá para `http://localhost/PlanMilT`.
   - Comece a explorar!

---

### Para Usuários Avançados 🧑‍🔧 (Linux)

1. **Instale o Apache e o PHP:**
   - Use o gerenciador de pacotes (e.g., `apt`, `yum`) para instalar:
     ```bash
     sudo apt update
     sudo apt install apache2 php libapache2-mod-php sqlite3
     ```
   - Habilite o serviço do Apache:
     ```bash
     sudo systemctl start apache2
     sudo systemctl enable apache2
     ```

2. **Configure o Projeto:**
   - Clone o repositório:
     ```bash
     git clone https://github.com/your-repo/PlanMilT.git
     ```
   - Mova os arquivos para o diretório do servidor web:
     ```bash
     sudo mv PlanMilT /var/www/html/
     ```
   - Ajuste as permissões:
     ```bash
     sudo chown -R www-data:www-data /var/www/html/PlanMilT
     sudo chmod -R 755 /var/www/html/PlanMilT
     ```

3. **Verifique o SQLite3:**
   - Certifique-se de que o arquivo `bd.db` está no diretório correto.
   - Verifique as permissões de leitura e escrita para o `www-data`.

4. **Acesse a Aplicação:**
   - Abra um navegador e vá para `http://localhost/PlanMilT`.

---

### Solução de Problemas 🔧
- Se encontrar problemas com o PHP ou SQLite, verifique se todas as extensões necessárias do PHP (e.g., `pdo_sqlite`) estão habilitadas.
- Verifique o console do navegador para erros de JavaScript.

---

Se precisar de mais ajuda, confira a página de **[FAQ](#)**!
